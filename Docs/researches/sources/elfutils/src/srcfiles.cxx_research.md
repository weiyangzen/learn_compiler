# Research: sources/elfutils/src/srcfiles.cxx

Source group: `group-004720-4dd92a059c80`
Grouped report: `Docs/researches/groups/group-004720-4dd92a059c80_research.md`

## `sources/elfutils/src/srcfiles.cxx`
- Purpose: implements a DWARF source-file lister that loads modules through `dwfl_standard_argp()`, walks compilation units, resolves source paths, and optionally emits a ZIP archive of the discovered files.
- Important symbols/configuration: `debug_sourcefiles` is a global `set<pair<string, Dwfl_Module*>>`; `canonicalize_path()` removes `.`/`..` components; `collect_sourcefiles()` walks CUs with `dwarf_nextcu()`, extracts `DW_AT_comp_dir`/source tables, and populates the set; optional flags are `null_arg`, `verbose`, `CU_only`, `zip`, and `no_backup`.
- Dependencies: `libdwfl` and `libdw` for CU/file enumeration; optional `libarchive` for `zip_files()`; optional `debuginfod` for source retrieval by build ID; `fts.h` handling is gated by `BAD_FTS`.
- Integration role: `main()` delegates module loading to `dwfl_standard_argp()`, calls `dwfl_getmodules()` with `collect_sourcefiles()`, then either prints paths or streams a ZIP to stdout.
- Risks: the documented `--zip`/`--null` incompatibility is not enforced in `parse_opt()` or `main()`; `ndirs` is logged in verbose mode even if `dwarf_getsrcdirs()` fails, so it can be uninitialized; ZIP setup calls such as `archive_write_open_fd()` are not checked for failure; output deduplicates only by `(path,module)` so identical paths from different modules still repeat.
- Study notes: CU-only mode still iterates file-table entries but substitutes `cuname`, relying on the set to collapse duplicates; relative source names are resolved only through `comp_dir`; debuginfod lookup falls back to local `open()` unless `--no-backup` is set.
