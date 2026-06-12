# Research: sources/distcc/src/state.c

## Purpose
Writes per-process binary state files so the distcc monitor can discover what each client/server process is currently doing.

## Important APIs/data structures
- `dcc_state_prefix` names files like `binstate_<pid>`.
- Static `local_state`, `remote_state`, and `my_state` track process-local state blobs.
- `dcc_get_phase_name()` maps `enum dcc_phase` values to human-readable strings.
- `dcc_note_state()` records phase/file/host/slot state to disk.
- `dcc_note_state_slot()` updates the selected slot for local or remote state.
- `dcc_remove_state_file()` removes the current process’s state file.

## Control flow
`dcc_note_state()` first selects `my_state` via `direct_my_state(target)`, fills fixed metadata fields, optionally updates the file and host strings, records the current phase, opens the state file in the state directory, and writes the entire `struct dcc_task_state` as one binary blob. `dcc_remove_state_file()` reconstructs the same file name and unlinks it at exit.

## Dependencies
Depends on `tempfile.c` for the state directory path, utility string helpers like `dcc_find_basename()`, and low-level exact-write helpers.

## Integration points
Writers live in client/server runtime paths, while readers are in `mon.c` per the file comment. `where.c` and other scheduling code annotate slots and phases through this module.

## Risks
The on-disk format is native-endian, native-layout, and explicitly private, so it is fragile across versions and architectures. `direct_my_state(DCC_UNKNOWN)` can leave `my_state` unset and just logs an error. Concurrent readers must tolerate truncation or stale files.

## Test/build signals
The main signal is monitor visibility: active distcc processes should produce readable state files under the state directory and remove them on clean exit. Corrupt or orphaned files are expected edge cases that readers must handle.
