# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-syscall.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-syscall.c`
Purpose: validates system calls fail persistently inside active transactions but succeed inside suspended ones, for both `sc` and optionally `scv`. Important symbols: `getppid_tm()`, `failure_is_persistent()`, `failure_is_syscall()`, `have_htm_nosc()`, and 10-second timed stress loop. Integration role: core ABI semantics test for TM versus syscall interaction. Risks/study notes: it treats too many transient aborts as test failure and exits with TEXASR/TFIAR diagnostics, so unstable environments can manifest as infrastructure noise rather than semantic regression.
