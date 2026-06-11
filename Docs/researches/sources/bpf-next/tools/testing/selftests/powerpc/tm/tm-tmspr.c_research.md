# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-tmspr.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-tmspr.c`
Purpose: stress test for corruption of TM SPRs (`TFIAR`, `TFHAR`, `TEXASR`) under concurrency and context switching. One thread type seeds/checks `TFIAR`/`TFHAR`; the other repeatedly aborts transactions and checks `TEXASR_FS`. Dependencies: pthreads, many threads (`10 * nproc`), HTM helpers, and direct SPR access. Integration role: broad concurrency robustness check for TM SPR save/restore. Risks/study notes: `passed` is a shared unsynchronized global, acceptable here because any failure only needs to be observed, but it is not race-clean.
