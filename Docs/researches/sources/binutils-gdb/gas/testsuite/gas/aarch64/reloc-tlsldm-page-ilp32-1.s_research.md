# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-page-ilp32-1.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-page-ilp32-1.s`
ILP32-flavored page-form TLSLDM test, notable because the surrounding arithmetic uses `w` registers while `adrp` still materializes into `x0`. It checks ABI-sensitive mixed-width handling.
