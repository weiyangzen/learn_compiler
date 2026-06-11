# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-again.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-again.sh`
- Purpose: reruns an existing results directory by reusing prior built artifacts and transforming stored `qemu-cmd` files.
- Important symbols: option parser for `--bootargs`, `--duration`, `--link`, `--remote`, etc.; copies or reuses the old run tree; rewrites `qemu-cmd` files using `kvm-transform.sh`; then executes batches or dry-runs.
- Dependencies/integration: sources `functions.sh`, expects prior `scenarios` and `torture_suite` metadata, and calls `kvm-end-run-stats.sh`.
- Risks/study notes: supports several copy/link modes including in-place reuse; correctness depends on previous run tree shape and preserved qemu metadata comments.
