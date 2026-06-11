# Research: sources/binutils-gdb/gdb/auto-load.c

Source group: `group-000283-af2011777a3b`
Grouped report: `Docs/researches/groups/group-000283-af2011777a3b_research.md`

## `sources/binutils-gdb/gdb/auto-load.c`
- Purpose: implementation of GDB auto-loading for per-objfile scripts and `.debug_gdb_scripts` section entries, including security policy, per-program-space de-duplication, CLI plumbing, and diagnostics.
- Important symbols/configuration: `AUTO_SECTION_NAME`, `DEBUGLINK_SECTION_NAME`, booleans `debug_auto_load`, `auto_load_gdb_scripts`, `global_auto_load`, `auto_load_local_gdbinit`, strings `auto_load_dir`, `auto_load_safe_path`, per-pspace `auto_load_pspace_info`, and helpers like `file_is_auto_load_safe`, `auto_load_objfile_script`, `load_auto_scripts_for_objfile`, `auto_load_info_scripts`.
- Dependencies: extensive ties to objfile/program-space registries, extension-language abstraction (`extension_language_defn`), BFD section/debuglink APIs, CLI command registration, path utilities, regex/fnmatch, observers, and selftest registration.
- Integration role: on `new_objfile`, `load_auto_scripts_for_objfile` loads `foo-gdb.*` style scripts and parses `.debug_gdb_scripts`; on `all_objfiles_removed`, cached loaded-script state is cleared. It also exposes `set/show/info auto-load` commands and safe-path mutation commands.
- Security model: files must pass `file_is_auto_load_safe`, which matches against `auto_load_safe_path_vec`, supports `$datadir`/`$debugdir`, tilde expansion, canonicalized aliases, wildcard patterns, and emits one-time user guidance when blocked.
- Risks: behavior depends on path normalization details and fnmatch semantics; mismatches between raw and canonical paths can be subtle. Loaded-script de-duplication keys on `(name, language)` rather than fully canonical content, so different resolution contexts sharing a name may collapse. Section parsing treats malformed entries conservatively and stops on some corruption. Safety and search path are distinct; a script can be found but still refused.
- Study notes: this file mixes policy, storage, UI, and loading logic; the smallest conceptual slices are safe-path expansion/matching, per-pspace loaded-script tracking, objfile-associated filename loading, and section-entry execution.
