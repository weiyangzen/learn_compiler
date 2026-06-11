# Research: sources/binutils-gdb/gdb/machoread.c

Source group: `group-000327-8034c87e7a31`
Grouped report: `Docs/researches/groups/group-000327-8034c87e7a31_research.md`

## `sources/binutils-gdb/gdb/machoread.c`
- Purpose: Mach-O symbol reader for GDB, including minimal-symbol population, OSO companion object processing, DSYM lookup, and relocation support for debug sections.
- Important symbols: `oso_el`, `macho_symtab_add_minsym`, `macho_symtab_read`, `macho_add_oso_symfile`, `macho_symfile_read_all_oso`, `macho_check_dsym`, `macho_symfile_read`, `macho_symfile_relocate`, `macho_symfile_offsets`.
- Symbol ingestion: scans main executable symbol table, emits minimal symbols for non-debugging entries, and tracks `N_OSO` ranges for deferred debug loading.
- OSO/DSYM handling: can sort/group archive-member OSOs, open archives, rebase OSO sections by matching symbols against the main executable, and prefer a UUID-matched `.dSYM` bundle when present.
- Dependencies: BFD Mach-O APIs, DWARF initialization/frame building, GDB objfile/symfile infrastructure, minimal symbol reader, complaints/warnings.
- Integration role: registered as the `sym_fns` handler for Mach-O BFD flavour; also installs `set/show debug mach-o`.
- Risks: large amount of hard-coded Mach-O stab-state logic; section rebasing depends on name matching and symbol correspondence; stabs-only OSO support is explicitly unimplemented.
- Study notes: the interesting design point is split debug ingestion: main executable first, then OSO or DSYM side files.
