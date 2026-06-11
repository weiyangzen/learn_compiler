# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd-intel64-inval.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-movsxd-intel64-inval.s`
Purpose: negative tests for Intel64-flavor `movslq/movsxd` usage. Important items: bad destination widths (`%cx/%ecx`) and wrong source width for `movsxd` in both syntaxes. Integration role: ISA-flavor-specific operand validation. Risks/study notes: compare with the valid Intel64 file; Intel64 accepts different non-REX semantics than AMD64 in this suite.
