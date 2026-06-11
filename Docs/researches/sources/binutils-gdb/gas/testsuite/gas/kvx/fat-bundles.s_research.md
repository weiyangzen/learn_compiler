# Research: sources/binutils-gdb/gas/testsuite/gas/kvx/fat-bundles.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/kvx/fat-bundles.s`
Purpose: KVX bundling test where each bundle intentionally expands to eight syllables using instructions with immediate extensions. Dependencies/integration: assembler must correctly count syllables contributed by base ops plus extension words and respect `;;` bundle termination. Risks/study notes: comments document intended syllable counts, which are the central oracle.
