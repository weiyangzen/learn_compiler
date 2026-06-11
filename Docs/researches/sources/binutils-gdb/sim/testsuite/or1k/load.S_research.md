# Research: sources/binutils-gdb/sim/testsuite/or1k/load.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/load.S`
- Purpose/config: extensive OR1K load/store regression for word/byte/halfword loads (signed and unsigned) and stores, using both forward and backward offsets. It includes both `.rodata` fixtures and writable `.data` buffers.
- Key symbols/deps/integration/risks: local `TEST_LW` drives many cases; study points are endianness-visible byte/halfword expectations and backward-offset store patterns into `buffer2..buffer4`. Multiple `TODO`s note missing unaligned-access coverage, so this is strong aligned-memory coverage only.
