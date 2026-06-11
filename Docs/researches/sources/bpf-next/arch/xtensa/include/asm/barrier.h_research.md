# Research: sources/bpf-next/arch/xtensa/include/asm/barrier.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/barrier.h`
Purpose: memory barrier definitions for Xtensa.
Key pieces: `__mb()` emits `memw`; read barrier is compiler-only; SMP barriers alias to local ones; special atomic barriers are compiler barriers for `S32C1I`.
Integration/risk/study: weak-looking `__rmb()` is intentional per architecture semantics; verify device/CPU ordering assumptions against `memw` usage elsewhere.
