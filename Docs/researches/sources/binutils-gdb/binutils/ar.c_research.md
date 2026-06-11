# Research: sources/binutils-gdb/binutils/ar.c

Source group: `group-000154-aadc342d3636`
Grouped report: `Docs/researches/groups/group-000154-aadc342d3636_research.md`

## `sources/binutils-gdb/binutils/ar.c`
- Purpose: main implementation of `ar` and `ranlib`, covering archive inspection, extraction, modification, symbol-table writing, thin archives, deterministic mode, MRI mode dispatch, and plugin-aware operation.
- Important symbols/configuration: global operation flags (`operation`, `write_armap`, `deterministic`, `postype`, `newer_only`, `make_thin_archive`, `full_pathname`, `ar_truncate`, `counted_name_mode`), option parsing in `decode_options`, archive traversal helpers (`map_over_members`, `get_pos_bfd`), file mutation paths (`delete_members`, `move_members`, `replace_members`, `write_archive`), and `open_inarch`.
- Dependencies: BFD archive API, `arsup` MRI helpers, `binemul` emulation hooks, `plugin.h`, `filenames.h`, `bucomm` utility/error functions, and libc filesystem calls (`stat`, `chmod`, temp files, rename).
- Integration role: central archive tool in the suite, with `ranlib` behavior embedded via `is_ranlib` and `ranlib_main`; delegates target/emulation-specific append/replace semantics to `binemul` and reuses `extract_file` from the same TU for MRI support.
- Risks/study notes: heavy global mutable state and dual-mode `ar`/`ranlib` behavior make reasoning non-local; archive member chains are manipulated directly via `archive_next`, so pointer-order bugs matter; deterministic mode changes semantics of `-u`; extraction path sanitizes member names unless `--output` is used, which is security-relevant.
