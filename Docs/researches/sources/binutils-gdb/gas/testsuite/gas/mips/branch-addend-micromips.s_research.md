# Research: sources/binutils-gdb/gas/testsuite/gas/mips/branch-addend-micromips.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/branch-addend-micromips.s`
Mixed ISA-mode branch-addend test from microMIPS code into non-microMIPS `foo`, using `bal` with `+0x10000` addends. Important configuration is `.set noreorder` and explicit ISA switches, which make mode-bit/relocation handling the core concern.
