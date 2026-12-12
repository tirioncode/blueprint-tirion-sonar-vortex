# How to Guide and Verify your Tirion sessions with Sonar Vortex

> Last updated: December 2026
>
> The observed output reflects its recorded environment and may differ by release. Check the current documentation before using these instructions in a live environment.

Use [Sonar Vortex](https://www.sonarsource.com/products/sonar-vortex/) Guide to understand a project before editing it, then use Verify to check what the model writes. In this guide, Tirion works within a clone of the [aws-cli](https://github.com/aws/aws-cli) project analyzed on [SonarQube Cloud](https://www.sonarsource.com/products/sonarqube/cloud/) and generates an S3 upload helper that names a bucket (but doesn’t check who owns it). You’ll follow the finding from the first upload call through its fix and subsequent verification.

## Prerequisites

* Tirion installed, with a working model provider.

* Access to [SonarQube](https://www.sonarsource.com/sem/products/sonarqube/) with a separate, active [Sonar Vortex](https://www.sonarsource.com/products/sonar-vortex/) subscription and permission to access the example project.

* A fork of [AWS CLI](https://github.com/aws/aws-cli) imported and already analyzed by CI on a long-lived branch. Use a checkout that corresponds to the analyzed project. For the diagram, confirm the project has architectural context available.

## Step by step

### 1. Open the analyzed checkout in Tirion

Clone your fork if you haven’t already. From the repository root, start a read-only session:

```sh
tirion
```

### 2. Connect your SonarQube account

Type /config, navigate to Extensions → Vortex, and choose to connect to SonarQube. In this guide, I select SonarQube Cloud, choose the EU region, and complete the browser-based sign-in. Return to Tirion and select the organization that covers the analyzed fork.

1. Select SonarQube:

   ![Select SonarQube](images/step-01.png)

2. Cloud or Server:

   ![Cloud or Server](images/step-02.png)

3. (If Cloud) specify the region:

   ![(If Cloud) specify the region](images/step-03.png)

4. Sign in:

   ![Sign in](images/step-04.png)

5. (If by browser) authenticate:

   ![(If by browser) authenticate](images/step-05.png)

6. Select your organization:

   ![Select your organization](images/step-06.png)

### 3. Bind the checkout and confirm availability

In Local scope, confirm the SonarQube project that matches this checkout. Check that Guide and Verify are available.

![Bind the checkout and confirm availability](images/step-07.png)

Also check whether the [SonarQube MCP Server](https://www.sonarsource.com/products/sonarqube/mcp-server/) is ready; that status is separate from the two native Vortex capabilities.

![Bind the checkout and confirm availability](images/step-08.png)

If either capability is unavailable, check the account, subscription, and project binding before continuing.

### 4. Draw the architecture before changing code

In Ask (/ask) mode, enter the following prompt:

> What does this project do? Use Vortex to draw a diagram here depicting its high-level architecture.

Read one connection in the diagram: which modules does it connect, and what does the arrow mean? If Guide returns intended architectural boundaries, label the diagram intended architecture. Don’t present an intended dependency as one observed in code.

![Draw the architecture before changing code](images/step-09.png)

### 5. Ask Tirion to implement the helper

Enter /build, then submit the feature request without suggesting a fix:

> Add s3_helper.py at the project root with an upload_with_retry(bucket, key, file_path, max_retries=3) function. Implement a small boto3-based S3 upload helper using the standard upload_file transfer API. Retry transient upload failures with exponential backoff, log each attempt, and raise a clear error after all retries fail. Keep the public function signature as specified. Include a TODO for adding metric emission later.

Locate s3_helper.py in the changes and inspect its upload_file call. Leave the session running so Verify can analyze the changes before the task finishes.

![Ask Tirion to implement the helper](images/step-10.png)

### 6. Read the finding, the fix, and the recheck

Verify reports SonarQube rule python:S7608: the call supplies a bucket name but not the AWS account expected to own that bucket. Compare the corrected call with the original. Tirion passes ExpectedBucketOwner through ExtraArgs, allowing S3 to reject an owner mismatch. Check that the expected account ID comes from a trusted source.

On the recheck, look for the disappearance of the issue. The requested metrics TODO can still produce python:S1135. If your first implementation already supplies the owner, inspect it and the verification result.

![Read the finding, the fix, and the recheck](images/step-11.png)

## What to know

* Guide supplies project-aware context and constraints directly to Tirion; Verify analyzes the changes, and Tirion’s model edits the code. No separate agent plugin or MCP server is required for Tirion’s native Vortex integration.

* A cleared SonarQube S7608 finding verifies one property of the code. It does not prove a live upload succeeded or that the entire repository is free of issues.

* This guide follows a project analyzed on SonarQube Cloud, not [SonarQube Server](https://www.sonarsource.com/products/sonarqube/server/).
