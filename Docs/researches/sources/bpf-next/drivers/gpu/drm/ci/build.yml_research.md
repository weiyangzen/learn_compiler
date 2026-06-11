# Research: sources/bpf-next/drivers/gpu/drm/ci/build.yml

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/build.yml`
- Purpose: GitLab CI job definitions for architecture-specific kernel builds and IGT builds.
- Important symbols/config: `.build` template runs `drivers/gpu/drm/ci/build.sh`; `.build:arm32`, `.build:arm64`, `.build:x86_64` set `DEFCONFIG`, `KERNEL_IMAGE_NAME`, `KERNEL_ARCH`; `igt:*` jobs override script to `build-igt.sh`; `testing:*` add debug Kconfig options, upload enablement, and merge fragments.
- Dependencies/integration/risk/study notes: extends shared templates and tags from imported CI configs; integration role is the build layer feeding later static-check, kunit, and hardware/software test stages; risks are duplicated arch-specific values across jobs and reliance on imported templates/rules not visible here.
