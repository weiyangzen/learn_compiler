# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/empty-orphan.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/empty-orphan.s`
Purpose: defines an empty custom alloc section `.orphan_data` and a normal `.data` word. Integration role: tests orphan-section handling when the orphan exists but contains no bytes. Risk: section flags `"a"` make it visible to placement logic even though it is empty.
