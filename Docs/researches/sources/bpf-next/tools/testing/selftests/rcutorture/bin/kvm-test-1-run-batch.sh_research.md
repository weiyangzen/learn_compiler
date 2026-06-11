# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-batch.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-batch.sh`
- Purpose: runs one batch of already-prepared scenario directories concurrently.
- Important symbols: validates scenario names, sources qemu settings from the first `qemu-cmd`, starts jitter, computes affinities via `kvm-get-cpus-script.sh`, backgrounds `kvm-test-1-run-qemu.sh` per scenario, waits for `build.run` sentinels to disappear.
- Dependencies/integration: sits between high-level batching and per-QEMU execution.
- Risks/study notes: affinity allocation is stateful across scenarios in the batch; scenario naming restrictions are enforced with a regex.
