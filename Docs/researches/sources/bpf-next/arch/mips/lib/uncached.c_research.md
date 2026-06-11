# Research: sources/bpf-next/arch/mips/lib/uncached.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lib/uncached.c`
Purpose: run a function via an uncached alias of its code and stack.

Important symbols/configuration: `run_uncached(void *func)` remaps the current stack pointer and function pointer into CKSEG1 or XKPHYS uncached space, then `jalr`s through the uncached alias.

Dependencies/integration: depends on MIPS segment-address rules and cache alias macros.

Risks: only supports specific cached-origin address ranges; anything else is `BUG()`. Assumes simple call/return ABI without complex stack argument sharing.

Study notes: useful for hardware operations that must not observe cached instruction/data behavior.
