# Research: sources/binutils-gdb/sim/testsuite/h8300/movmd.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/movmd.s`
- Purpose/integration: `h8sx` block-move test for `movmd.b/.w/.l`, verifying transfer count, pointer advancement, and destination boundaries for byte/word/long bulk copies.
- Important symbols/deps: paired `*_src`/`*_dst` arrays in `.data`; `memcmp` from `testutils.inc` validates copied ranges; `r4` holds count, `er5`/`er6` act as source/destination pointers.
- Risks/study notes: focused nominal-path coverage only; it checks exact byte count by probing the first untouched element after the copied region, which is useful when validating simulator loop counts.
