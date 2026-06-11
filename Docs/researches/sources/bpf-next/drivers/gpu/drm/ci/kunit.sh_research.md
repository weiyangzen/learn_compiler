# Research: sources/bpf-next/drivers/gpu/drm/ci/kunit.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/kunit.sh`
- Purpose: shell wrapper to run DRM KUnit tests under `tools/testing/kunit/kunit.py`.
- Important symbols/config: requires `KERNEL_ARCH`/`LLVM_VERSION`, invokes `setup-llvm-links.sh`, prepends `/usr/bin`, and runs with `--kunitconfig=drivers/gpu/drm/tests` plus `LLVM=1`.
- Dependencies/integration/risk/study notes: depends on KUnit tooling and QEMU packages provided by job YAML; integration role is fast architecture-specific unit-test execution; risk is minimal error handling beyond shell `set -euo pipefail`.
