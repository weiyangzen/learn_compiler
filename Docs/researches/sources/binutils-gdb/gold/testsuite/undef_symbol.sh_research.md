# Research: sources/binutils-gdb/gold/testsuite/undef_symbol.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/undef_symbol.sh`
- Purpose: checks the linker emitted the expected undefined-reference error for `a`.
- Deps/role: greps `undef_symbol.err` for exact message text. Risk/study: depends on stable error wording including output file name.
