# Research: sources/distcc/src/backoff.c

## Purpose
`backoff.c` tracks temporarily failed remote hosts and removes them from candidate host lists for a configurable cool-down period.

## Important APIs/Data Structures
- `dcc_backoff_is_enabled()`: checks whether `DISTCC_BACKOFF_PERIOD` is nonzero.
- `dcc_enjoyed_host(...)`: clears a host's backoff marker after a successful use.
- `dcc_disliked_host(...)`: marks a host as temporarily bad.
- `dcc_remove_disliked(...)`: filters a host list in place, removing entries still inside the backoff window.
- Internal helpers `dcc_get_backoff_period()` and `dcc_check_backoff()` read the environment and inspect per-host timefiles.

## Control Flow
The file lazily reads `DISTCC_BACKOFF_PERIOD`, defaulting to 60 seconds. Successful hosts have their `"backoff"` timefiles removed; failed hosts get marked. Before host selection, `dcc_remove_disliked()` walks the linked list and frees entries whose backoff timestamps are still fresh.

## Dependencies
It depends on the host-definition type, timefile helpers (`dcc_mark_timefile`, `dcc_remove_timefile`, `dcc_check_timefile`), tracing, and standard file/time APIs.

## Integration Points
`compile.c` calls `dcc_disliked_host()` on remote failures and `dcc_enjoyed_host()` on good or excused outcomes. Host-list preparation can call `dcc_remove_disliked()` so the scheduler avoids retrying recently failing servers.

## Risks
The policy is coarse: it blacklists whole hosts for a fixed interval regardless of failure type. `dcc_remove_disliked()` frees removed host nodes directly, so callers must treat the passed list as exclusively owned. A backoff period of zero disables the feature entirely, changing retry dynamics substantially.

## Test/Build Signals
Useful runtime signals are trace lines indicating active backoff and host removal. Tests should cover success clearing, failure marking, environment override of the period, and list filtering behavior across timestamp boundaries.
