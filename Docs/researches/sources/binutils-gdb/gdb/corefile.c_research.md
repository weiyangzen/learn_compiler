# Research: sources/binutils-gdb/gdb/corefile.c

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/corefile.c`
Purpose: target-agnostic core/exec helper layer above the target vector. It handles exec/core consistency checks, typed memory reads/writes, and CLI state for the global BFD target selector.

Important symbols/configuration:
- `reopen_exec_file()` re-stats `current_program_space->exec_bfd()` and reattaches the exec if its mtime changed.
- `validate_files()` warns on exec/core mismatch via `core_file_matches_executable_p` and on newer execs than cores.
- `memory_error_message()` / `memory_error()` normalize `TARGET_XFER_*` failures into user-facing exceptions.
- `read_memory_object()` is the central retry loop over `target_xfer_partial`; `read_memory`, `read_stack`, and `read_code` are thin wrappers.
- `safe_read_memory_*`, `read_*_integer`, `read_memory_typed_address`, `write_memory_*` provide endian-aware scalar access helpers.
- `gnutarget`, `gnutarget_string`, `set_gnutarget_command()`, and `complete_set_gnutarget()` back `set/show gnutarget`.

Dependencies:
- Heavy use of inferior/program-space state (`current_inferior`, `current_program_space`), target transfer APIs, BFD metadata, integer extract/store helpers, and observer/interpreter notification hooks.

Integration role:
- This is the common utility layer used by higher-level consumers and by the core target implementation in `corelow.c`.
- `INIT_GDB_FILE(core)` wires legacy `core-file` and `set/show gnutarget` CLI commands.

Risks:
- `read_memory_object()` assumes forward progress from `target_xfer_partial`; a buggy target returning `TARGET_XFER_OK` with zero bytes would hang.
- `memory_error()` only maps known statuses; unexpected enums rely on earlier normalization.
- `gnutarget` is global process state, so target-format selection is shared across operations.

Study notes:
- Distinguish “safe” read helpers returning status from throwing helpers.
- `write_memory_with_notification()` is the path that updates observers; plain `write_memory()` does not.
