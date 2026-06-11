# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/option-arch.s`
Purpose: positive `.option arch` scoping/versioning test. It starts with file-level `rv64ic`, then uses push/pop and direct ISA-string replacement to show function-level acceptance can diverge from file attributes without mutating the file-level arch. Dependencies are versioned extension parsing and mode scoping; study note: the inline comments explain intended attribute vs local-assembly separation.
