# Research: sources/binutils-gdb/include/same-inode.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/same-inode.h`
- Purpose: portable `SAME_INODE(a, b)` macro for testing whether two `stat` results identify the same file.
- Important symbols: platform-specialized `SAME_INODE` definitions for old VMS, native Windows, and generic POSIX.
- Integration role: lets higher-level code compare files without embedding per-platform inode quirks.
- Risks/study notes: Windows special-cases zero `st_ino`/`st_dev` as “information unavailable,” so equality is intentionally rejected there; macro assumes callers pass struct expressions with `st_ino` and `st_dev` members of the expected shape.
