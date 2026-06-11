# Research: sources/binutils-gdb/gold/testsuite/script_test_15b.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/script_test_15b.sh`
- Purpose: checks `.bss` placed in middle of RW segment and therefore included in file image.
- Deps/role: expects equal-ish file/mem sizes and `.bss .data .data.extra` ordering. Risk/study: verifies nuanced ELF segment construction, not section headers alone.
