# Research: sources/coccinelle/ci/trace-cmd/pipeline.yml

## Purpose
This GitLab CI child pipeline provisions a dedicated trace-cmd-enabled runner VM, optionally rebuilds its reusable template, builds and tests Coccinelle under tracing, stores the compressed trace artifact, and tears the infrastructure down afterward.

## Important APIs/Data Structures
- `workflow.rules`: enables execution for merge requests and branch pipelines.
- Stages:
  - `create-runner`
  - `install-template`
  - `create-template`
  - `build-and-test`
  - `clean`
- Shared variables:
  - `CI_TEMPLATE_REGISTRY_HOST`
  - `TF_STATE_NAME`
  - `TF_ROOT`
  - `TF_VAR_CI_PIPELINE_ID`
- Jobs:
  - `create-runner`: Terraform plan/apply with conditional template selection.
  - `install-template`: runs `prepare-template.sh` on the provisioned runner when `rebuild_template == "True"`.
  - `create-template`: runs `create-template.py` in a Python+CloudStack image.
  - `build-and-test`: records kernel scheduling traces, builds Coccinelle, runs `spatch.opt` tests, extracts and compresses `trace.dat`.
  - `clean`: Terraform destroy plus GitLab Terraform state deletion.
- `.runner-tags`: dynamic runner tags supplied by the parent pipeline YAML generator.

## Control Flow
1. The child pipeline starts only for MR or branch contexts.
2. `create-runner` provisions the ephemeral VM using Terraform; if the cached template is current, it passes `-var template=coccinelle-trace-cmd`.
3. If a rebuild is needed, `install-template` bootstraps the VM and `create-template` snapshots it into a reusable CloudStack template.
4. `build-and-test` runs on the trace-capable runner, records scheduler events, compiles the project, executes batch test suites, extracts the trace, fixes ownership, and compresses the artifact.
5. `clean` always destroys infrastructure and removes Terraform state.

## Dependencies
- GitLab CI with child-pipeline support.
- Terraform image from GitLab registry.
- Python CloudStack image for template creation.
- Shared files under `ci/trace-cmd`.
- Sudo-enabled runner with `trace-cmd`, OPAM, compiler toolchain, and system libraries from the prepared template.

## Integration Points
- Triggered by the YAML produced from `check-template-changed.py`.
- Uses `prepare-template.sh` and `create-template.py` as subordinate provisioning steps.
- Integrates Terraform state, CloudStack infrastructure, GitLab artifacts, and Coccinelle’s own build/test commands in one pipeline.

## Risks
- Infrastructure orchestration spans Terraform, CloudStack, GitLab, and in-guest provisioning, so failures can occur at many boundaries.
- `resource_group: trace-cmd-vm` serializes access, which protects shared infra but can create queueing bottlenecks.
- The artifact path and ownership fix assume a specific runner user and root-owned `trace.dat`.
- Hardcoded package/image versions and endpoint conventions may age poorly.

## Test/Build Signals
- The `build-and-test` job is the main signal: it compiles Coccinelle, runs both C and C++ test suites in batch mode, and emits a compressed trace artifact.
- The presence of `clean` with `when: always` is a strong operational reliability signal for CI hygiene.
