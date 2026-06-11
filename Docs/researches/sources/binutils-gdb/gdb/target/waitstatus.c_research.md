# Research: sources/binutils-gdb/gdb/target/waitstatus.c

Source group: `group-000366-61aa37a4be86`
Grouped report: `Docs/researches/groups/group-000366-61aa37a4be86_research.md`

## `sources/binutils-gdb/gdb/target/waitstatus.c`
- Purpose: implementation of debug-string formatting for `target_waitstatus`.
- Important symbols/configuration:
  - `target_waitstatus::to_string ()` prints kind-specific payloads.
  - Uses `target_waitkind_str` and `gdb_signal_to_symbol_string`.
  - `DIAGNOSTIC_ERROR_SWITCH` forces exhaustive enum handling at compile time.
- Dependencies: `waitstatus.h`, signal stringification.
- Integration role: diagnostics/logging support for wait-event reporting.
- Risks:
  - New `TARGET_WAITKIND_*` values must be added here or compilation should fail due to the diagnostics pragma.
  - `EXECD` formatting assumes stored pathname lifetime is valid, which depends on correct `target_waitstatus` ownership behavior.
- Study notes: concise but useful for understanding which wait kinds carry payload data.
