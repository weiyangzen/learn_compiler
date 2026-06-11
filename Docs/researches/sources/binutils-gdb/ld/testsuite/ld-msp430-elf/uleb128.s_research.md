# Research: sources/binutils-gdb/ld/testsuite/ld-msp430-elf/uleb128.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/uleb128.s`
Data layout with symbols `bar/foo/foo2`, then text emits `.word` diffs and `.uleb128` diffs requiring 1-byte vs 2-byte encodings. Role is variable-length relocation/output-size handling. Study symbol distance encoding.
