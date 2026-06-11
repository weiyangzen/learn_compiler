# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/macro_op.s`
Purpose: macro-instruction expansion coverage on LA64. Important symbols/config: `li.w`, `li.d`, `la`, `la.global`, `la.local`, `la.abs`, `la.pcrel`, `la.got`, and TLS address macros (`la.tls.*`). Dependencies/integration: validates pseudo-op lowering into relocation sequences. Risks/study notes: this is the main place to inspect user-facing address-construction macros.
