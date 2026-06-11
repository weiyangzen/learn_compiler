# Research: sources/bpf-next/arch/powerpc/math-emu/math.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/math.c`
Primary PowerPC FP-unavailable emulator: decodes trapped instructions, maps them to helper functions, marshals operands from `current->thread.TS_FPR`, records exceptions into FPSCR via `record_exception()`, optionally updates CR1, and advances `nip` or reports trap/illegal status. Important symbols are the opcode tables/macros, `record_exception()`, and `do_mathemu()`. Dependencies include soft-fp state, thread FP save area, user instruction fetch, and many helper files in this directory; integration role is the architecture’s central software-FP dispatcher. Risks are decoder coverage gaps, exact FPSCR/CR side-effect accuracy, and reliance on stubs for some operations.
