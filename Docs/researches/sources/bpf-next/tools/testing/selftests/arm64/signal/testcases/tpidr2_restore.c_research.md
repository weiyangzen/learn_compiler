# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_restore.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_restore.c`
- Purpose/role: verifies that TPIDR2 is restored after a signal handler mutates it.
- Key symbols/deps/risks: `save_tpidr2()` snapshots the initial register, `modify_tpidr2()` increments it in-handler, and `check_tpidr2()` compares post-handler state with the snapshot. Integration role is restore-path validation rather than frame-layout inspection.
