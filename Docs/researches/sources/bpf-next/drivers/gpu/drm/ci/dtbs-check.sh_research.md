# Research: sources/bpf-next/drivers/gpu/drm/ci/dtbs-check.sh

Source group: `group-001622-5929a8dbc842`
Grouped report: `Docs/researches/groups/group-001622-5929a8dbc842_research.md`

## `sources/bpf-next/drivers/gpu/drm/ci/dtbs-check.sh`
- Purpose: shell wrapper for `make dtbs_check` with LLVM toolchain wiring.
- Important symbols/config: requires `KERNEL_ARCH` and `LLVM_VERSION`, invokes `setup-llvm-links.sh`, seeds `defconfig`, runs `make ... dtbs_check`, and uses the same exit-102-on-log-nonempty convention.
- Dependencies/integration/risk/study notes: depends on clang/lld packages and kernel DT validation targets; integration role is compiled DTB schema validation by architecture; risks are resetting config to plain `defconfig` instead of job-specific fragments and stderr-as-warning heuristics.
