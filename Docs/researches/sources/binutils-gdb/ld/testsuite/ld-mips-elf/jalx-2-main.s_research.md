# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-2-main.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/jalx-2-main.s`
Purpose: Main program that calls microMIPS internal and external functions plus `printf`. Important symbols/config: microMIPS `internal_function`, `main`, string `$LC0`, `jal` calls to both internal and external targets. Integration/risk/study: linker must choose ordinary `jal` vs `jalx` style transfers correctly across ISA modes.
