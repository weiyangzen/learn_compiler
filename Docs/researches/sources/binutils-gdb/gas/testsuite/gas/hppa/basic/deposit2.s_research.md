# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit2.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/deposit2.s`
Word-oriented deposit syntax (`depw/depwi`) with zeroing and `%sar`-driven variable-position forms, covering both register and immediate sources. It integrates as the newer PA-RISC spelling for deposit operations and helps distinguish fixed-position vs `%sar` encodings; risk is still mainly positive-only coverage.
