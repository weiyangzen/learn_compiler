# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-exec.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-exec.c`
Purpose: verifies a suspended transaction does not survive `exec`. The parent path starts and suspends a transaction then `execl()`s itself with `--child`; the child path attempts another `tbegin/tsuspend` and checks `failure_is_nesting()` is false. Dependencies: `tm.h` helpers and `utils.h`. Integration role: tests kernel cleanup of TM state across exec boundary. Risks/study notes: success is inferred from lack of nesting failure after exec, not from inspecting inherited state directly.
