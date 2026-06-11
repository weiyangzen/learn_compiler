# Research: sources/bpf-next/drivers/gpu/drm/ci/build.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/build.sh`
- Purpose: main kernel CI build script for DRM-focused cross-arch builds, optional external-fixes merges, config mutation, packaging, and artifact upload.
- Important symbols/config: chooses `GCC_ARCH`, `DEBIAN_ARCH`, and curated `DEVICE_TREES` by `KERNEL_ARCH`; rewrites linker PATH to force `bfd`; merges external-fixes branches if present; builds kernel image, DTBs, modules, copies CI payloads into `install/`, optionally uploads individual files and `kernel-files.tar.zst`.
- Dependencies/integration/risk/study notes: depends on Debian packages, `.gitlab-ci/container/*` hooks, `merge_config.sh`, `scripts/config`, S3 upload tooling; integration role is artifact producer for device/LAVA/software-driver test jobs; risks are mutable git state in CI, branch-based pull logic altering build input, and many commands assume environment variables are correctly populated.
