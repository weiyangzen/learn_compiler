# Research: sources/bpf-next/arch/m68k/include/asm/math-emu.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/math-emu.h`
Purpose: mixed C/assembly interface for the m68k floating-point emulator, including status/control-bit definitions, in-memory FP register layout, debug printing, and many assembler helper macros for user access and instruction fetch. Important symbols are `struct fp_ext`, `struct fp_data`, `FPDATA`, FPSR/FPCR bit constants, debug flags, and the assembler offsets/macros like `fp_get_fp_reg`, `getuser`, and `printf`. Dependencies include `<asm/setup.h>`, thread layout constants (`TASK_THREAD`, `THREAD_FPREG`), and `current->thread.fp`. Risks/study notes: this is ABI-coupled to both assembler and `FPSTATESIZE`; the comment explicitly warns that structure changes require synchronized offset and size updates.
