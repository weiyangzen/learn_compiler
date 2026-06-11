# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/section-order-1a.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/section-order-1a.s`
Purpose: many custom sections (`.text.foo`, `.text.bar`, `.data.small`, `.bar`, `.text.zzz`, `.data.bbb`) with global labels. Integration role: input for script tests that sort or group sections by name/prefix. Risk: note the label typo-like `bart` under section `.bar`; use the visible label, not the section name, when studying symbol maps.
