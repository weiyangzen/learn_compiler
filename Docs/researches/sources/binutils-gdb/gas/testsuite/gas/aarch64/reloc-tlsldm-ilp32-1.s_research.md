# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-ilp32-1.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/reloc-tlsldm-ilp32-1.s`
Despite the filename, the visible code still uses `x0` for the `adr :tlsldm:` reference; the point is likely the target ABI context rather than register width. It remains a minimal TLSLDM relocation acceptance test.
