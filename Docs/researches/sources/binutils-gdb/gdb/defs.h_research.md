# Research: sources/binutils-gdb/gdb/defs.h

Source group: `group-000295-61e662afa730`
Grouped report: `Docs/researches/groups/group-000295-61e662afa730_research.md`

## `sources/binutils-gdb/gdb/defs.h`
Purpose: foundational GDB-wide definitions header. It includes host/config/BFD basics, declares global runtime paths (`gdb_sysroot`, `gdb_datadir`, `python_libdir`, `debug_file_directory`), key enums (`language`, `auto_boolean`, `return_value_convention`, `lval_type`, `info_proc_what`, `symbol_needs_kind`, `user_selected_what_flag`), numerous cross-module hooks/globals, and the `INIT_GDB_FILE` macro used for auto-generated initialization. Dependencies are broad by design: config, BFD, host defs, UI file, utils, and optional native `nm.h`. Integration role: shared substrate every major GDB subsystem builds on; many files in this manifest rely on `language_*`, `INIT_GDB_FILE`, and utility declarations defined here. Risks/study notes: this is a high-coupling header with many legacy hooks and macros; the `language` enum order matters for demangling priority and is not just descriptive.
