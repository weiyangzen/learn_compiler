# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.xml`
XML composition for 32-bit PowerPC with Linux extras, AltiVec, and VSX. The important difference from `powerpc-vsx32.xml` is inclusion of `power-linux.xml` between FPU and vector fragments. Its role is to make Linux-only pseudo-registers part of the generated ABI. Study note: this file is a clear example of how GDB distinguishes OS-neutral and OS-specific layouts by fragment inclusion rather than ad hoc C logic.
