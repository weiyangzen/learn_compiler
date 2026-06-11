# Research: sources/binutils-gdb/include/elf/pj.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/pj.h`
- Purpose: picoJava relocation numbers plus a few architecture/calling-convention flags in `e_flags`.
- Important symbols: `EF_PICOJAVA_NEWCALLS` and `EF_PICOJAVA_GNUCALLS` encode ABI-level calling convention variants.
- Risks/study notes: Numeric gaps in relocation values are visible and presumably ABI-preserved. Calling-convention flags imply link compatibility is not reducible to machine ID alone.
