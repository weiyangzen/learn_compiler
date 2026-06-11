# Research: sources/bpf-next/arch/xtensa/include/asm/asmmacro.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/asmmacro.h`
Purpose: foundational Xtensa assembly macro library for loops, exception-table annotations, unaligned extraction, fallback instruction emulation, and ABI abstraction.
Key pieces: `__loop*` family, `EX(handler)`, `__src_b`/`__ssa8`, `do_nsau`, `do_abs`, and the big windowed-vs-call0 ABI register/call macro set.
Integration/risk/study: one of the most important headers for reading Xtensa asm; many later files are written in terms of these ABI and loop abstractions rather than raw instructions.
