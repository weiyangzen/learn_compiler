# Research: sources/binutils-gdb/gold/testsuite/script_test_12b.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_12b.c`
- Purpose: companion input sections `.x1`..`.x4` with different values to expose ordering.
- Symbols/config: arrays `b1..b4` in named sections. Integration: paired with `script_test_12a.c` so link order becomes observable at runtime. Risk/study: values are chosen so interleaved vs grouped ordering can be distinguished by masks.
