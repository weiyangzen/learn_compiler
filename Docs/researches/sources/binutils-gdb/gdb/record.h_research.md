# Research: sources/binutils-gdb/gdb/record.h

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/record.h`
- Purpose: shared declarations for record/replay subsystems.
- Important symbols:
  - `record_method` enum distinguishes no recording, full recording, and branch trace recording.
  - `record_print_flag` / `record_print_flags` define formatting features for higher-level history printing.
  - Exposes command-list globals so backends can register subcommands beneath `record` and `set/show record`.
  - Declares lifecycle helpers (`record_disconnect`, `record_detach`, `record_mourn_inferior`, `record_kill`), common queries (`find_record_target`), and start/stop entrypoints.
- Dependencies:
  - Pulls in waitstatus definitions and enum-flags support.
  - References target, inferior, command, and frame-unwinder types without defining backend logic.
- Integration role: contract layer between `record.c`, concrete record targets, and callers elsewhere in GDB.
- Risks:
  - Small API surface but still relies on global command lists and process-wide state.
- Study notes: this header is mostly organizational; the actionable behavior is in `record.c` and backend implementations.
