# Research: sources/binutils-gdb/gdb/features/sparc/sparc32-cpu.xml

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/sparc/sparc32-cpu.xml`
SPARC32 general-register fragment covering `g*`, `o*`, `l*`, and `i*` windows with regnums 0-31. Important configuration is naming `sp` and `fp` aliases directly in the register file. It serves as the user-register baseline for 32-bit SPARC descriptions. Study note: register windows are represented as flat named registers here; the dynamic windowing behavior is outside this file.
