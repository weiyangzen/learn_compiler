# Research: sources/binutils-gdb/gdb/filesystem.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/filesystem.c`
- Purpose: implements target-side filesystem-kind selection and CLI plumbing for `set/show target-file-system-kind`.
- Key symbols: `file_system_kind_{auto,unix,dos_based}`, global `target_file_system_kind`, `effective_target_file_system_kind`, and `target_lbasename`.
- Dependencies: target architecture probe via `gdbarch_has_dos_based_file_system (current_inferior ()->arch ())`; basename helpers `dos_lbasename`/`unix_lbasename`; CLI registration via `add_setshow_enum_cmd`.
- Integration role: centralizes how GDB interprets target-reported paths, especially absolute-path and separator semantics for remote/shared-library/source paths.
- Risk/study note: comparisons use pointer identity against the canonical string constants, so callers must use the exported constants rather than equivalent heap strings.
