# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run.sh`
- Purpose: per-scenario build-and-run driver that produces `qemu-cmd`, builds kernels if needed, and optionally boots/tests them.
- Important symbols: `config_override_param()` merges Kconfig sources; reuses existing kernels for reruns; invokes `kvm-build.sh`; computes vCPU count using `configNR_CPUS.sh` and boot-param reducers; emits a “bare-metal” reproduction recipe; stores `qemu-cmd` plus critical `#` metadata comments.
- Dependencies/integration: core bridge between config fragments and executable scenarios, used by `kvm.sh` and batch rerun flows.
- Risks/study notes: metadata comments in `qemu-cmd` are an ABI for downstream scripts; build-only mode is a first-class path.
