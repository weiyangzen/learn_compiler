# Research: sources/bpf-next/tools/perf/tests/shell/kvm.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/kvm.sh`
- Purpose: smoke tests for `perf kvm` stat, record/report, buildid-list, and live stat modes.
- Important symbols/config: `setup_qemu()` picks an arch-specific `qemu-system-*`, requires `/dev/kvm`, starts a minimal daemonized QEMU, then tests `perf kvm stat record/report`, host-only `kvm record/report`, build-id listing, and live stats under timeout.
- Dependencies/integration: depends on KVM, QEMU, permissions to record KVM events, and perf’s KVM tooling.
- Risks/study notes: startup assumptions are minimal and may be fragile on some arches; most assertions are about command viability and recognizable report text.
