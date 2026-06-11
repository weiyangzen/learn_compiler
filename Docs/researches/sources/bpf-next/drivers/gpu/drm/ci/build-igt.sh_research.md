# Research: sources/bpf-next/drivers/gpu/drm/ci/build-igt.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/build-igt.sh`
- Purpose: CI script to build and install `igt-gpu-tools`, generate a flattened `ci-testlist.txt`, package `/igt`, and upload it to S3-backed artifacts.
- Important symbols/config: `generate_testlist()` parses `test-list.txt`, expands subtests by running each binary with `--list-subtests`, and writes `ci-testlist.txt`; Meson options explicitly disable overlay/chamelium/valgrind and may disable `xe_driver` on ARM/ARM64; `IGT_VERSION`, `KERNEL_ARCH`, `FDO_CI_CONCURRENT`, and S3 vars steer behavior.
- Dependencies/integration/risk/study notes: depends on git, meson, ninja, architecture-specific library paths, and `ci-fairy s3cp`; integration role is upstream of test jobs that download `igt.tar.gz`; risks are shell parsing fragility, silent `|| true` on subtest enumeration masking broken tests, and hardcoded library paths.
