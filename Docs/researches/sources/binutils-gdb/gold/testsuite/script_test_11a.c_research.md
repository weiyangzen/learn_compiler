# Research: sources/binutils-gdb/gold/testsuite/script_test_11a.c

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_11a.c`
- Purpose: tests linker-defined `__foo_start/__foo_end` against a variable placed in `.foo`.
- Symbols/config: `buffer1/2` marked `used`, `foo` in section `.foo`, extern linker symbols `__foo_start/__foo_end`. Role: runtime verifier for section-boundary symbol generation. Risk/study: pointer subtraction is in bytes because symbols are `char`.
