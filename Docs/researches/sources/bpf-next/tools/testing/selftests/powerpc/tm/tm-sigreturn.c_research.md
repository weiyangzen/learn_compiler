# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-sigreturn.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-sigreturn.c`
Purpose: verifies entering sigreturn while in a suspended transaction causes the kernel to discard the transaction. The handler itself begins+suspends a transaction and returns; outer code triggers SIGSEGV inside another transaction and expects the abort path to set `ret == 2`. Dependencies: HTM, ppc64le-only skip, and signal setup. Integration role: checks reclaim/discard behavior during sigreturn, especially around TM SPR restoration. Risks/study notes: result semantics are encoded by literal values written in inline asm, so tracing the labels is necessary to see why `2` is the expected final state.
