# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/cross4.c

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/cross4.c`
Purpose: places static `foo()` in custom section `.nocrossrefs` and stores its address in global `dummy`. Integration role: useful for scripts that reject or detect references into forbidden sections. Risk/study note: the function itself is `static`, but its address escapes through `dummy`.
