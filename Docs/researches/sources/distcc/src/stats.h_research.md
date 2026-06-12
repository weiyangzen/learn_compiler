# Research: sources/distcc/src/stats.h

## Purpose
Declares the public stats-reporting API and the event taxonomy used by distccd workers and the stats server.

## Important APIs/data structures
- `enum stats_e` names connection accepts, rejections, compile success/failure/timeout, client disconnects, and a catch-all `STATS_OTHER`.
- `stats_text[]` maps those events to log-friendly strings.
- Exported functions cover initialization, child-process setup, event logging, compile-success reporting, and the stats server loop.

## Control flow
The header defines a producer/consumer contract: workers emit `stats_e` events and the dedicated stats process aggregates them.

## Dependencies
Requires `struct timeval` visibility at include sites because compile-success reporting carries start/stop times.

## Integration points
Included by `serve.c` and daemon/prefork code to report events, and by `stats.c` itself for shared enum meanings.

## Risks
The enum order is coupled to counter indexing and `stats_text[]`, so insertion mistakes would silently corrupt reporting unless all arrays and switch statements stay aligned.

## Test/build signals
Compilation with correct `timeval` visibility and coherent stats output labels are the main signals.
