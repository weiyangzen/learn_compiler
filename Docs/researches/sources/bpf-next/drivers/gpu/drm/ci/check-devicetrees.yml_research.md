# Research: sources/bpf-next/drivers/gpu/drm/ci/check-devicetrees.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/check-devicetrees.yml`
- Purpose: GitLab CI definitions for DT schema validation jobs (`dtbs_check` and `dt_binding_check`).
- Important symbols/config: `.dt-check-base` installs LLVM + Python venv + `dtschema`, sets `SCHEMA="display:gpu"`, and treats exit code `102` as allowed failure for warnings-only cases; per-job `SCRIPT_NAME` chooses `dtbs-check.sh` or `dt-binding-check.sh`.
- Dependencies/integration/risk/study notes: depends on `.build:*` templates and shell scripts in this directory; integration role is static validation focused on DRM/display DT bindings and compiled DTBs; risk is that warnings are surfaced only as special exit code and schema scope is constrained to `display:gpu`.
