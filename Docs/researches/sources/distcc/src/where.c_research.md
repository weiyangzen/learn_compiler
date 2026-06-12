# Research: sources/distcc/src/where.c

## Purpose
Chooses a host/slot on which a distcc job should run and acquires the corresponding CPU lock, blocking and retrying until capacity becomes available.

## Important APIs/data structures
- `dcc_pick_host_from_list_and_lock_it()` is the main scheduling entry point for distributed jobs.
- `dcc_lock_local()` and `dcc_lock_local_cpp()` lock local-only execution slots.
- Internal `dcc_lock_one()` scans hostlists and slot indices while attempting `dcc_lock_host()`.
- `dcc_read_localslots_configuration()` forces hostlist parsing so local slot settings are loaded.

## Control flow
The main path loads the host list, removes disliked hosts, and passes it to `dcc_lock_one()`. That function loops forever: iterate slot numbers, then iterate hosts, skip hosts whose `n_slots` is exhausted at that slot index, try to lock `"cpu"` for the host/slot, and return on success after annotating slot state with `dcc_note_state_slot()`. If every slot is busy, it sleeps via `dcc_lock_pause()`, using `DISTCC_PAUSE_TIME_MSEC` or a default 1 second.

## Dependencies
Depends on hostlist parsing/filtering, lockfile primitives, logging, utility helpers, and state tracking.

## Integration points
This is part of client-side scheduling before connection/dispatch. Local lock helpers support non-distributed work such as preprocessing or fallback local compilation.

## Risks
The loop is intentionally blocking and unbounded, so starvation or bad hostlists manifest as indefinite waits. Hostlist memory appears leaked on the happy path after selection. Scheduling fairness is simple slot scanning rather than a richer policy.

## Test/build signals
Good signals are correct host selection under mixed local/remote capacity, respect for local slots configuration, and retry sleep behavior when all hosts are busy.
