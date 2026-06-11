# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-sigreturn-nt.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-sigreturn-nt.c`
Purpose: tests returning from a signal handler with the CPU suspended transactionally but without marking TM state in the signal context MSR. The handler starts a transaction, suspends, and skips the trapping instruction via NIP increment. Integration role: checks kernel sigreturn behavior for “CPU in suspended TM state but signal frame not marked transactional.” Risks/study notes: the test is small but targets a subtle state mismatch between hardware and signal-frame metadata.
