# Research: sources/elfutils/src/arlib.c

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/arlib.c`
Purpose: support library for constructing archive symbol tables and long-name tables in GNU/Linux `ar` format.

Important symbols/configuration:
- Global `struct arlib_symtab symtab`.
- `arlib_init()`: initializes three obstacks and seeds synthetic archive-member headers for `/` and `//`.
- `arlib_finalize()`: seals obstacks, pads to even lengths, writes archive header `ar_size`, fills symbol-count word, and adjusts symbol offsets for inserted tables.
- `arlib_fini()`: frees obstack storage.
- `arlib_add_symref()`: appends a symbol name and little-endian offset entry.
- `arlib_add_symbols()`: scans ELF sections and extracts exportable symbols from `SHT_SYMTAB` for `ET_REL` or `SHT_DYNSYM` for `ET_EXEC`/`ET_DYN`.

Dependencies/integration:
- Used by archive-manipulation tools to rebuild `/` symbol table and `//` long-name table.
- Depends on `libelf`/`gelf` for ELF iteration and `libeu`/`system.h` helpers.
- Honors `arlib_deterministic_output` from `arlib-argp.c`.

Risks:
- Symbol offsets are stored as 32-bit values; very large archives are explicitly rejected.
- Endianness handling is manual via `le_bswap_32`; archive index encoding assumptions are embedded here.
- `arlib_add_symbols()` includes non-undefined symbols broadly; compatibility is intentional but may include symbols from executables/DSOs that some tools wouldn’t expect.

Study notes:
- The key archive-layout subtlety is offset rebasing in `arlib_finalize()`: symbol-member offsets are corrected after total synthetic table sizes are known.
- Obstacks are used to avoid repeated reallocations while building variable-length binary blobs.
