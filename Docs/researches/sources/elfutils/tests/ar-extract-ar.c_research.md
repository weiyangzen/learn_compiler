# Research: sources/elfutils/tests/ar-extract-ar.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/ar-extract-ar.c`
- Purpose: recursively prints symbol index names and member headers for an archive, including nested archives.
- Important symbols: `ar_extract` checks `elf_getarsym` count (`narsym == 4` expected here), prints symbols, then iterates archive members with `elf_begin(-1, cmd, elf)` and recurses on `ELF_K_AR` members.
- Dependencies: `libelf/gelf`, `system.h`.
- Integration role: regression test for archive extraction APIs, nested archive traversal, and archive-symbol-table handling.
- Risks: hard-coded `narsym == 4` makes it fixture-specific; exits on any deviation instead of supporting arbitrary archives.
- Study notes: note use of `elf_begin(-1, ..., parent)` for nested members rather than reopening by FD/offset.
