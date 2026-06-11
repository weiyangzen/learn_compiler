# Research: sources/binutils-gdb/gold/testsuite/split_i386.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/split_i386.sh`
- Purpose: validates i386 split-stack fixups and diagnostics by pattern-matching disassembly/error output.
- Deps/role: `$EGREP` against transformed outputs; checks insertion of `__morestack`, `__morestack_non_split`, stack adjustments, failure diagnostics, and “cannot mix”. Risk/study: tightly coupled to exact instruction selection and disassembler syntax.
