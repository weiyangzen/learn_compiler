# Research: sources/binutils-gdb/gdb/contrib/gdb-add-index.sh

Source group: `group-000292-b5bfbf687c3e`
Grouped report: `Docs/researches/groups/group-000292-b5bfbf687c3e_research.md`

## `sources/binutils-gdb/gdb/contrib/gdb-add-index.sh`
- Adds `.gdb_index` or DWARF-5 `.debug_names` to an existing binary, optionally also to a `.gnu_debugaltlink` companion file.
- Important symbols: env overrides `GDB/OBJCOPY/READELF`, option `--dwarf-5`, symlink resolution loop, temp side files (`.gdb-index`, `.debug_names`, `.debug_str*`), `handle_file` logic for merging/updating `.debug_str`.
- Dependencies/integration: generated from `configure` placeholders `@PKGVERSION@/@VERSION@`; invoked directly and by `cc-with-tweaks.sh`; depends on GDB’s `save gdb-index`, readelf section dumps, objcopy section edits. Risks are ELF-section surgery and alternate-debug-file handling; failure modes are often tool/format dependent rather than script logic alone.
