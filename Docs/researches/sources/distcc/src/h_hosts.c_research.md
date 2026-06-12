# Research: sources/distcc/src/h_hosts.c

## Purpose
- Standalone inspection tool for host-list parsing and environment-driven host discovery.

## Important APIs/Data Structures
- Uses `main` to call `dcc_get_hostlist`.
- Works with `struct dcc_hostdef` records declared in `hosts.h`.
- Supports verbose logging to expose parsing details.

## Control Flow
- Optionally enables verbose tracing with `-v`.
- Calls `dcc_get_hostlist`, reports errors, and then prints the parsed hosts and counts.
- Reads host configuration indirectly from environment variables or default host files through `dcc_get_hostlist`.

## Dependencies
- Depends directly on `hosts.h` and `exitcode.h`.
- Network headers are included, but substantive parsing is delegated to `hosts.c`.

## Integration Points
- Useful for debugging the same host-selection path used by the distcc client.
- Exposes how `DISTCC_HOSTS` and fallback files affect actual scheduling inputs.

## Risks
- The harness inherits all ambiguity from the host-spec grammar while adding little validation of its own.
- Output format is ad hoc, so external scripts should not depend on it as a stable interface.

## Test/Build Signals
- Good smoke test for `dcc_get_hostlist` and `struct dcc_hostdef` wiring.
- Build success confirms that host parsing remains linkable in a standalone utility.
