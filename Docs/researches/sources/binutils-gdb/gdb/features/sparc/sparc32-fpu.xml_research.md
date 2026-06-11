# Research: sources/binutils-gdb/gdb/features/sparc/sparc32-fpu.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/sparc/sparc32-fpu.xml`
SPARC32 floating-point fragment with `f0`-`f31` as 32-bit singles at regnums 32-63. Integration role is straightforward: it fills the FPU slot between CPU regs and control regs in full target descriptions. Risk is minimal, but the explicit numbering means fragment reuse assumes the standard SPARC layout.
