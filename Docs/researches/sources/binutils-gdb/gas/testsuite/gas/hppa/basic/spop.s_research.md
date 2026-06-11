# Research: sources/binutils-gdb/gas/testsuite/gas/hppa/basic/spop.s

Source group: `group-000226-d699c761813e`
Grouped report: `Docs/researches/groups/group-000226-d699c761813e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/hppa/basic/spop.s`
Special-function operation coverage for `spop0`..`spop3` with varying operand counts, large op values, and optional `,n`, plus an inline note about a gas parsing bug around `5 %r5`. It integrates as parser coverage for awkward spop operand grammars; the comment is the key study note because it documents a real ambiguity the tests are skirting.
