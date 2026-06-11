# Research: sources/binutils-gdb/gdb/filesystem.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/filesystem.h`
- Purpose: public interface for target filesystem semantics independent of host filesystem rules.
- Key symbols: exported kind strings, global `target_file_system_kind`, macros `IS_TARGET_DIR_SEPARATOR`, `IS_TARGET_ABSOLUTE_PATH`, `HAS_TARGET_DRIVE_SPEC`, plus `target_lbasename` and `effective_target_file_system_kind`.
- Dependencies: relies on host-independent filename macros like `IS_DOS_DIR_SEPARATOR` and `IS_UNIX_ABSOLUTE_PATH`.
- Integration role: lets path-handling code ask “what would the target OS mean?” without hardcoding Unix vs DOS behavior.
- Risk/study note: macros also key off pointer equality to `file_system_kind_dos_based`; passing non-canonical string values would silently select Unix behavior.
