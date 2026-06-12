# Research: sources/distcc/include_server/test_data/distcc/src/state.h

## Purpose
Declares APIs and data structures for recording distcc task state in memory and in binary state files.

## Important APIs/Data Structures
- `enum dcc_phase`: ordered lifecycle states from `DCC_PHASE_STARTUP` through `DCC_PHASE_DONE`.
- `struct dcc_task_state`: stores struct size, magic, client pid, filename, host description, slot, current phase, and next pointer.
- APIs: `dcc_get_state_dir`, `dcc_open_state_file`, `dcc_note_state`, `dcc_remove_state_file`, `dcc_get_phase_name`, `dcc_note_state_slot`.
- Constant `DCC_STATE_MAGIC`.

## Control Flow
Callers open or locate the state file, record phase transitions with file and host metadata, optionally assign slots, and remove the state file at exit.

## Dependencies
Uses `size_t` and standard C linkage guards for C++ consumers.

## Integration Points
Included by `distcc.h`, which makes state tracking part of the global distcc internal API. `distcc.c` registers `dcc_remove_state_file` with `atexit`.

## Risks
The enum order is semantically significant for on-disk state compatibility. Changing struct layout or field order can break readers of native-format state files.

## Test/Build Signals
The comments about binary-state-file ordering and atomic write size provide strong hints that this is a real persistence contract, not decorative metadata.
