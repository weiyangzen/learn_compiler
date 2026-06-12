# Research: sources/gcc/contrib/reghunt/examples/reg-watch

## Purpose
Thin wrapper that runs the `reg-watch.awk` formatter over a `reghunt` log.

## Important APIs/Data Structures
It contains only `awk -f reg-watch.awk "$@"`.

## Control Flow
All control flow is delegated to the AWK script; this file just forwards command-line arguments.

## Dependencies
Requires `awk` and the sibling `reg-watch.awk`.

## Integration Points
Convenience entry point for turning verbose `reg-hunt` output into a compact visual trace.

## Risks
The wrapper assumes the AWK script is reachable by relative path from the current directory.

## Test/Build Signals
Successful execution produces the formatted range trace emitted by `reg-watch.awk`.
