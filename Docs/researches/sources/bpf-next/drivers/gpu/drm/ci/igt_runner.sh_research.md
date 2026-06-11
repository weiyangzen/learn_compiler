# Research: sources/bpf-next/drivers/gpu/drm/ci/igt_runner.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/igt_runner.sh`
- Purpose: DUT-side test runner for IGT that loads kernel modules if needed, downloads packaged IGT artifacts, shards the caselist, runs `igt-runner`, emits JUnit via `deqp-runner`, and flags lockdep regressions.
- Important symbols/config: exports `IGT_FORCE_DRIVER`, augments `PATH`/`LD_LIBRARY_PATH`, moves modules for selected drivers, applies optional skip/flake/baseline files from `/install/xfails`, appends `core_getversion` if missing, and returns `101` on detected lockdep failure.
- Dependencies/integration/risk/study notes: depends on environment from Mesa CI `setup-test-env.sh`, S3-hosted `igt.tar.gz`, `igt-runner`, `deqp-runner`; integration role is the common execution payload for hardware and software-driver test jobs; risks include architecture detection via `uname -m`, odd `tar --zstd` use against `.gz`, and implicit reliance on debugfs paths.
