# Research: sources/binutils-gdb/include/elf/mt.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/mt.h`
- Purpose: MS1/MS2 (“MT”) relocation numbers, CPU flags, and fixed hardware-stack constants.
- Important symbols: `EF_MT_CPU_*` selects CPU generation; `MT_STACK_VALUE` and `MT_STACK_SIZE` expose architectural memory-mapped stack placement.
- Risks/study notes: The stack constants are ABI assumptions visible to tools, not just backend implementation details. CPU mask is tiny, so any future expansion needs careful flag allocation.
