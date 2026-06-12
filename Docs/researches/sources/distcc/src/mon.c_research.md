# Research: sources/distcc/src/mon.c

## Purpose
- Implements the file-based monitoring backend that reads per-job state records from the distcc state directory and returns them as an in-memory linked list.

## Important APIs/Data Structures
- Exports `dcc_mon_poll` and `dcc_task_state_free`.
- Internal helpers include `dcc_mon_kill_old`, `dcc_mon_read_state`, `dcc_mon_check_orphans`, `dcc_mon_load_state`, `dcc_mon_do_file`, and `dcc_mon_insert_sorted`.
- Operates on `struct dcc_task_state` records defined outside the listed file set.

## Control Flow
- `dcc_mon_poll` finds the state directory, iterates directory entries, filters relevant files, loads each state record, and inserts valid tasks into a sorted linked list.
- `dcc_mon_do_file` opens one file, ages out stale entries, loads the state, and rejects orphaned processes.
- `dcc_mon_load_state` allocates one task node and validates it via read/orphan checks.
- `dcc_task_state_free` walks and frees the resulting linked list.

## Dependencies
- Depends on `mon.h`, `io.c` for `dcc_close`, and unlisted state-directory/path helpers.
- Uses directory iteration, process existence probes, file timestamps, and raw file reads.

## Integration Points
- This is the backend consumed by both `distccmon-text` and the GTK monitor.
- It translates filesystem state maintained by distcc clients into monitor-friendly runtime objects.

## Risks
- State-file parsing is intentionally tolerant, so monitors may silently skip malformed or transient entries.
- Orphan detection via `kill(pid, 0)` can be ambiguous across permissions or PID reuse windows.
- Sorting and filtering assumptions affect UI stability and user interpretation.

## Test/Build Signals
- Strong candidate for fixture-driven integration tests using synthetic state directories.
- Comments and helper structure suggest monitor resilience is prioritized over strict failure behavior.
