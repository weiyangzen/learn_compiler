# Research: sources/binutils-gdb/gold/testsuite/script_test_15.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_15.c`
- Purpose: data-layout fixture for `.data`, custom `.data.extra`, and zero-initialized `zeroes`.
- Symbols/config: `data`, `extra` in `.data.extra`, `zeroes[1024]`, trivial `main`. Role: linked under different scripts to test `.bss` placement in segments/file image. Risk/study: `zeroes` must remain large enough to make `.bss` placement visible.
