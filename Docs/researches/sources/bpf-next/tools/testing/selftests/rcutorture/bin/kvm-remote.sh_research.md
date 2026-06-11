# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-remote.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-remote.sh`
- Purpose: distributes KVM torture batches across remote systems.
- Important symbols: can start from a fresh `kvm.sh --buildonly` run or an existing run; packages bins/results into a tarball; generates per-batch `kvm-remote-N.sh` launchers; uses ssh/scp-over-stdin, `checkremotefile()`, `startbatches()`, and final result collection.
- Dependencies/integration: deeply tied to the local run-tree structure, ssh availability, and helper scripts like `kvm-again.sh`, `kvm-end-run-stats.sh`.
- Risks/study notes: operationally complex; recovery logic mostly handles transient ssh failures by retrying, but state is still file/sentinel based.
