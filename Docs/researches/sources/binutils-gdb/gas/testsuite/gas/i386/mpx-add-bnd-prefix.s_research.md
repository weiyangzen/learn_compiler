# Research: sources/binutils-gdb/gas/testsuite/gas/i386/mpx-add-bnd-prefix.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/mpx-add-bnd-prefix.s`
Purpose: tests `-madd-bnd-prefix` behavior on calls/jumps/returns and interactions with existing `rep`/`bnd` prefixes. Important symbols/config: label `foo`, comments describing expected prefix insertion or non-insertion; integration role: option-driven instrumentation/regression file rather than plain mnemonic validation; risks/study notes: external assembler flags are essential context here.
