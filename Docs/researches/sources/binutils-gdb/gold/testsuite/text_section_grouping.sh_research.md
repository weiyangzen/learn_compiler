# Research: sources/binutils-gdb/gold/testsuite/text_section_grouping.sh

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/text_section_grouping.sh`
- Purpose: validates grouped and non-grouped function ordering for text-section reordering.
- Deps/role: `awk` relative-order checks on two outputs: default grouping and `--no-text-reorder`. Risk/study: comments document intended precedence: unlikely < startup < hot.
