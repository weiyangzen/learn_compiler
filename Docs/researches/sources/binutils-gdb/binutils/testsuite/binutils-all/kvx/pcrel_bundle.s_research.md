# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/kvx/pcrel_bundle.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/kvx/pcrel_bundle.s`
Purpose: KVX instruction-bundle fixture around PC-relative loads and calls. Key symbols/config: repeated `pcrel $r0 = @pcrel(.table)` sequences, bundle separators `;;`, local `.table`, and `bar`. Integration: likely tests bundle-aware disassembly/relocation formatting for KVX. Risks/study: correctness depends on target instruction packing, not on control-flow semantics.
