# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm.sh`
- Purpose: top-level KVM torture orchestrator for building schedules, generating results trees, and executing batches.
- Important symbols: large option parser for configs, CPUs, duration, gdb, kasan/kcsan, remote, memory, jitter, etc.; file-locking via `flock` on `.kvm.sh.lock`; config derepetition and CPU sizing; greedy bin-packing into batches; generated shell script that exports `TORTURE_*` env, invokes `mktestid.sh`, runs batches, and calls `kvm-end-run-stats.sh`.
- Dependencies/integration: central entry point tying together nearly every other rcutorture helper. Assumes top-level kernel tree, mkinitrd availability, QEMU/KVM, and config fragment directories under `configs/$TORTURE_SUITE`.
- Risks/study notes: this is the main control plane. Many downstream scripts depend on exact result-tree files it emits (`batches`, `scenarios`, `qemu-cmd`, logs, markers).
