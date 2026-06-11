# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-14-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-14-invalid.s`
Small negative file for `sumlall` rejecting null operands and illegal operand shapes like plain scalar-vs-scalar or tuple-vs-tuple forms that are not supported for that mnemonic in this encoding family. It exists mainly to ensure mnemonic-specific restrictions survive copy/paste similarities with `smlall`/`umlal*`. Study note: concise but high-signal for family-specific parser branching.
