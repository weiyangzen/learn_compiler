# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-tar.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-tar.c`
Purpose: tests ptrace access to TAR/PPR/DSCR in normal TM context (not TM-suspended live state). The child establishes checkpoint values (`*_1`), transactional values (`*_2`), suspends only to notify the parent, then aborts so the tracer-modified checkpoint values (`*_4`) should become architecturally visible afterward. Key symbols: shared-memory handshake via `cptr[0]`/`cptr[1]`, `trace_tm_tar()`, `show_tar_registers()`, `show_tm_checkpointed_state()`, and `write_ckpt_tar_registers()`. Integration role: distinguishes live transactional register values from checkpointed TM regsets and verifies that ptrace writes to checkpoint state influence post-abort user state. Risks/study notes: `shmdt(&cptr)`/`shmdt(&pptr)` pass the address of the pointer variable, matching the rest of this test family but easy to scrutinize; success depends on forced abort after `b .`.
