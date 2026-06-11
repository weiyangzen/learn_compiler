# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-qemu.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-test-1-run-qemu.sh`
- Purpose: executes one `qemu-cmd` scenario, monitors it for timeout/hang, and records pid/affinity/retval metadata.
- Important symbols: decorates the raw QEMU command with optional `taskset`, redirects output, captures pid in `qemu-pid`, watches runtime against `seconds` and `TORTURE_SHUTDOWN_GRACE`, and kills hung QEMU.
- Dependencies/integration: depends on comment metadata appended to `qemu-cmd` by `kvm-test-1-run.sh`.
- Risks/study notes: hang detection is heuristic and console-log driven; GDB mode pauses timeouts and expects manual interaction.
