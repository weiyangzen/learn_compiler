# Research: sources/bpf-next/drivers/gpu/drm/ci/image-tags.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/image-tags.yml`
- Purpose: variable-only file pinning container, kernel, package repo, firmware, and optional component tags used across CI jobs.
- Important symbols/config: `CONTAINER_TAG` fans out to Debian build/test tags; `KERNEL_TAG`, `KERNEL_REPO`, `PKG_REPO_REV`, `FIRMWARE_TAG`, and conditional build tags define immutable inputs.
- Dependencies/integration/risk/study notes: integrates via variable expansion in imported/local GitLab jobs; role is reproducibility/control of external images and artifacts; risk is central tag drift affecting many jobs simultaneously.
