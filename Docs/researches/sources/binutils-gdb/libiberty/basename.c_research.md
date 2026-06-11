# Research: sources/binutils-gdb/libiberty/basename.c

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/basename.c`
- Purpose: portable `basename` returning a pointer into the input path.
- Important symbols:
  - `basename(const char *name)`.
  - `IS_DIR_SEPARATOR`, `DIR_SEPARATOR`, optional `DIR_SEPARATOR_2`.
  - DOS-family handling via `HAVE_DOS_BASED_FILE_SYSTEM`.
- Dependencies/configuration: uses `safe-ctype` for `ISALPHA`; behavior varies with host filesystem macros.
- Integration role: libc compatibility replacement for path splitting across Unix and DOS-like systems.
- Risks:
  - Returns pointer into original string, not an allocated copy.
  - Comment explicitly says behavior is undefined if path ends with a separator; code would return the terminating empty component.
- Study notes: Windows drive prefixes are skipped before scanning.
