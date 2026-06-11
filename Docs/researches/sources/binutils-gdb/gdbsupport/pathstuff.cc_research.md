# Research: sources/binutils-gdb/gdbsupport/pathstuff.cc

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/pathstuff.cc`
Purpose: concrete path/canonicalization helpers, environment-based standard directories, shell/temp naming, and parent/child path checks.

Key symbols: global `current_directory`; `gdb_realpath`, `gdb_realpath_keepfile`, `gdb_abspath`, `child_path`, `path_join`, `contains_dir_separator`, `get_standard_cache_dir`, `get_standard_temp_dir`, `get_standard_config_dir`, `get_standard_config_filename`, `find_gdb_home_config_file`, `get_shell`, `make_temp_filename`.

Dependencies/integration: depends on `pathstuff.h`, host/path macros from `host-defs.h` and `filenames.h`, tilde expansion, `stat`, environment variables, Windows `GetFullPathName`.

Risks/study notes: Windows path canonicalization intentionally preserves case and normalizes duplicated backslashes even for nonexistent files; `child_path` is separator-sensitive; directory helpers return empty string when no suitable env vars exist, except temp-dir lookup may throw via `error`.
