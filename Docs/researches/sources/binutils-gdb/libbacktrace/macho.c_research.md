# Research: sources/binutils-gdb/libbacktrace/macho.c

Source group: `group-000510-c73b9192563c`
Grouped report: `Docs/researches/groups/group-000510-c73b9192563c_research.md`

## `sources/binutils-gdb/libbacktrace/macho.c`
- Purpose: Mach-O backend mirroring ELF functionality at a smaller scope. It parses Mach-O headers/load commands, collects DWARF sections from `__DWARF`, loads symbol tables, handles fat binaries, and optionally resolves external dSYM bundles by UUID.
- Important symbols/configuration: local structs model Mach-O headers, fat headers, load commands, segments, sections, symbol tables, and UUIDs; `macho_add` is the central loader; `macho_add_fat` selects the right architecture slice; `macho_add_symtab` builds sorted `macho_symbol` arrays; `macho_add_dsym` searches `foo.dSYM/Contents/Resources/DWARF/foo`.
- Dependencies: `internal.h` helpers, Mach-O dyld APIs when available, standard directory/string APIs, and `backtrace_dwarf_add`.
- Integration role: provides the Mach-O implementation of `backtrace_initialize`; in dyld-enabled builds it iterates loaded images and installs a global `macho_syminfo` callback plus the best available fileline resolver.
- Risks: parser support is narrower than ELF support: no separate decompression logic here, limited section-name coverage, and architecture matching in fat binaries checks CPU type but not subtype; dSYM lookup is path-convention based and may miss nonstandard layouts.
- Study notes: compare `macho_add` with `elf_add` for the common pattern: parse container, build symbol index, gather DWARF buffers, then call `backtrace_dwarf_add`.
