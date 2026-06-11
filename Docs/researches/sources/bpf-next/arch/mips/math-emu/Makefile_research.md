# Research: sources/bpf-next/arch/mips/math-emu/Makefile

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/math-emu/Makefile`
Purpose: build manifest for MIPS software FPU emulation. It groups core emulator objects (`cp1emu.o`, IEEE helpers, dp/sp arithmetic, delay-slot emulation) and puts some helpers in `lib-y`, with optional debugfs support via `me-debugfs.o`. Study note: the split shows which files are linked as core emulator versus reusable math helper library.
