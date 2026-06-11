# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/ibt.s

Source group: `group-000165-0fb2d7495290`
Grouped report: `Docs/researches/groups/group-000165-0fb2d7495290_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/x86-64/ibt.s`
Purpose: same note skeleton as `empty.s`, but payload word `0x1` marks the IBT case implied by the filename. Key details: vendor `"GNU"`, note type `5`, property type `0xc0000002`, 4-byte property data. Role/risk/study: used to verify x86 property-bit decoding/printing; compare directly with `empty.s`, `shstk.s`, and LAM variants to see how a single payload bit changes expected tool output.
