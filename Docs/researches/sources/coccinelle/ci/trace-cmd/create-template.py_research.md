# Research: sources/coccinelle/ci/trace-cmd/create-template.py

## Purpose
This script rebuilds the CloudStack VM template used by the trace-cmd CI pipeline. It stops the pipeline VM, discovers its primary volume and Ubuntu OS type, deletes old templates with the canonical name, creates a fresh template from the volume, tags it with the bootstrap-script hash, and restarts the VM.

## Important APIs/Data Structures
- Custom exception `CannotExtract`: raised when an expected object cannot be extracted from an API response.
- `get_cloudstack_object(response, kind, index)`:
  - normalizes three CloudStack response shapes
  - supports direct list responses, keyed lists, and keyed single-object responses
- `main(cloudstack)` performs the template lifecycle.
- Environment variables:
  - `CI_PARENT_PIPELINE_ID`
  - `template_script_hash`
  - `CLOUDSTACK_API_KEY`
  - `CLOUDSTACK_SECRET_KEY`
- CloudStack operations:
  - `listVirtualMachines`
  - `stopVirtualMachine`
  - `listVolumes`
  - `listOsTypes`
  - `listTemplates`
  - `deleteTemplate`
  - `createTemplate`
  - `createTags`
  - `startVirtualMachine`

## Control Flow
1. Instantiate a CloudStack client from environment secrets.
2. Find the VM named `coccinelle-pipeline-<CI_PARENT_PIPELINE_ID>`.
3. Stop that VM.
4. Resolve the attached volume ID and the CloudStack OS type ID for `Ubuntu 20.04 LTS`.
5. Delete any existing templates named `coccinelle-trace-cmd`.
6. Create a new template from the stopped VM’s volume.
7. Tag the new template with `hash=<template_script_hash>`.
8. Restart the VM.

## Dependencies
- Python standard library `os`.
- Third-party `cs` CloudStack client.
- Shared CloudStack endpoint used elsewhere in the trace-cmd CI tooling.
- Assumes a VM created by the paired Terraform/GitLab pipeline already exists.

## Integration Points
- Consumes variables produced by `check-template-changed.py` and jobs defined in `pipeline.yml`.
- Operates on infrastructure created by the `create-runner` stage and on bootstrap state prepared by `prepare-template.sh`.
- The hash tag is the contract used later to decide whether the template is current.

## Risks
- Template deletion happens before new template creation, so a failure in the middle can leave no valid cached template.
- The script assumes the first matching VM, volume, and OS type are correct.
- Stopping and starting the shared VM introduces orchestration sensitivity and longer CI critical paths.
- Hardcoded OS description ties correctness to CloudStack catalog naming.

## Test/Build Signals
- Primary signal is infrastructure state transition, not unit-test output.
- A successful run should end with a restarted VM and a self-owned template tagged with the current bootstrap hash.
