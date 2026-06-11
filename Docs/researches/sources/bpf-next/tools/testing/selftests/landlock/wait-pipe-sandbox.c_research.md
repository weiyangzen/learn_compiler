# Research: sources/bpf-next/tools/testing/selftests/landlock/wait-pipe-sandbox.c

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/wait-pipe-sandbox.c`
- Purpose: helper binary for layered-sandbox exec/audit tests; syncs with a parent between successive sandboxing stages and performs negative checks after each layer.
- Key symbols: `sync_with()` is the reusable pipe handshake; three layers are modeled: inherited parent layer1, child-created FS-read-dir layer2, and child-created `LANDLOCK_SCOPE_SIGNAL` layer3.
- Dependencies: `wrappers.h`, inherited `PR_SET_NO_NEW_PRIVS`, `kill(getppid(), 0)` permission probe, and directory open checks.
- Integration role: demonstrates cumulative restrictions across independently enforced layers and provides deterministic checkpoints for a parent harness.
- Risks/study notes: assumes parent already set NNP and an initial signal-denying rule. Failure messages deliberately assert successful access as an error.
