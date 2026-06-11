# Research: sources/elfutils/src/arlib2.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/arlib2.c`
Purpose: tiny helper implementing long-file-name table insertion for archives.

Important symbols/configuration:
- `arlib_add_long_name(const char *filename, size_t filenamelen)`: appends `filename` plus `"/\n"` to `symtab.longnamesob` and returns offset relative to the long-name archive member payload.

Dependencies/integration:
- Called from `ar.c` through `remember_long_name()`.
- Depends on global `symtab` initialized by `arlib_init()`.

Risks:
- No deduplication: repeated long names are appended repeatedly.
- Assumes `symtab.longnamesob` is initialized and live.

Study notes:
- Very small, but central to how `ar` encodes names that do not fit in `struct ar_hdr.ar_name`.
