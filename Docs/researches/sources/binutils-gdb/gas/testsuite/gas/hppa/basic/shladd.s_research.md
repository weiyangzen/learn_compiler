# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shladd.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/shladd.s`
Large PA 1.1 matrix for `shladd` with shift counts `1/2/3`, plus `l` and `tsv` variants across the full arithmetic completer family. This is important opcode-selection coverage because the count is an explicit operand rather than encoded in the mnemonic name; the main risks are repetition and missing invalid-count tests.
