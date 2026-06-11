# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-zu.s

Source group: `group-000239-2cbb83cb6684`
Grouped report: `Docs/researches/groups/group-000239-2cbb83cb6684_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-apx-zu.s`
Positive APX ZU coverage for `imulzu` and `setzu*` in both syntaxes, plus contrasting `{nf}` and `{evex}` plain `imul`/`setg` forms marked as `ZU=0`; role is validating the dedicated ZU encodings and that nearby non-ZU forms stay distinct; risk is conflating EVEX presence with ZU semantics.
