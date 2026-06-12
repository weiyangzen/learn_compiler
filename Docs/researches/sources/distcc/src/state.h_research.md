# Research: sources/distcc/src/state.h

## Purpose
Defines the binary task-state structure and related enums used for process state files consumed by the distcc monitor.

## Important APIs/data structures
- `enum dcc_phase` encodes lifecycle states from startup through done.
- `enum dcc_host` distinguishes local, remote, and unknown tracking targets.
- `struct dcc_task_state` stores magic, pid, file, host, slot, phase, and a transient `next` pointer.
- `DCC_STATE_MAGIC` identifies valid state-file payloads.
- Exported APIs include `dcc_note_state()`, `dcc_remove_state_file()`, `dcc_get_phase_name()`, and `dcc_note_state_slot()`.

## Control flow
No logic lives here, but the enum ordering matters because comments note that readers expect phases in encounter order for history display.

## Dependencies
Assumes standard type visibility for `size_t` and the wider distcc macro environment. It also declares directory helpers implemented elsewhere.

## Integration points
Included by both state writers and monitor readers. The struct layout is the private disk format emitted by `state.c`.

## Risks
Because the binary layout is shared through this header, even small field changes can break monitor compatibility. The embedded `next` pointer is undefined on disk and must never be trusted by readers.

## Test/build signals
Successful monitor parsing and correct `DCC_STATE_MAGIC` recognition are the meaningful runtime signals. The header itself is a compile-time contract.
