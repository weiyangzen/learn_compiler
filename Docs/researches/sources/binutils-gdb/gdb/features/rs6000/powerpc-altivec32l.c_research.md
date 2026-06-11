# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.c

Source group: `group-000305-ccfdecd00687`
Grouped report: `Docs/researches/groups/group-000305-ccfdecd00687_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.c`
Generated 32-bit Linux + AltiVec description; it sets `powerpc:common`, emits core/FPU, adds Linux `orig_r3` and `trap`, then adds AltiVec types and regs into `tdesc_powerpc_altivec32l`. Important detail is that vector regnums begin at 73 because Linux occupies 71-72. Integration role is Linux user-space vector debugging; risk is regnum shifts relative to the non-Linux variant even though the vector block is otherwise identical.
