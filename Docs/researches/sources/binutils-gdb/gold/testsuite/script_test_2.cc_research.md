# Research: sources/binutils-gdb/gold/testsuite/script_test_2.cc

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_2.cc`
- Purpose: comprehensive runtime verifier for linker script `SECTIONS` features: absolute placement, `SUBALIGN`, symbol definitions, explicit data bytes, and `FILL`.
- Symbols/config: many linker-defined boundaries like `start_test_area`, `start_data`, `start_fill`, `test_addr_alias`; uses `strcmp`, `memcmp`, and integer-address assertions. Role: high-value integration test for output layout semantics. Risk/study: endian-tolerant only for one 15-byte data blob; exact addresses and fills are hard-coded.
