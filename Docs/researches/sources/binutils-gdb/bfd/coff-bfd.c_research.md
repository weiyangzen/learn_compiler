# Research: sources/binutils-gdb/bfd/coff-bfd.c

Source group: `group-000089-65b269c14d32`
Grouped report: `Docs/researches/groups/group-000089-65b269c14d32_research.md`

## `sources/binutils-gdb/bfd/coff-bfd.c`
- Purpose: exposes COFF symbol-table accessors for code outside the core BFD COFF internals.
- Important symbols: `bfd_coff_get_syment()` returns a canonicalized `internal_syment`; `bfd_coff_get_auxent()` returns a requested auxiliary entry and resolves deferred pointer-based indices.
- Dependencies: uses `coff_symbol_from()`/COFF native symbol layout from `coff-bfd.h`, plus `obj_raw_syments(abfd)` from COFF object data.
- Integration role: provides external consumers a safe way to read COFF-native symbol/aux records from generic `asymbol` objects.
- Behavior details: both functions validate that the symbol is truly backed by a COFF native symbol; `fix_value`, `fix_tag`, `fix_end`, and `fix_scnlen` convert cached pointers back into raw symbol-table indexes/offsets and then clear the fixup flags.
- Risks: mutates cached native-entry state by clearing fixup flags, so repeated calls are stateful; `fix_line` is explicitly unhandled.
- Study notes: this is a thin boundary layer, not relocation logic. The main thing to understand is how BFD stores COFF-native entries inside `coff_symbol_type` and lazily materializes raw indexes.
