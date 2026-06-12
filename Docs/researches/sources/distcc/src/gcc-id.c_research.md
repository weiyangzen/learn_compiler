# Research: sources/distcc/src/gcc-id.c

## Purpose
- Collects compiler identity strings and turns them into a DNS-SD-friendly subtype string for service discovery or advertisement.

## Important APIs/Data Structures
- Exported functions are `dcc_get_gcc_version`, `dcc_get_gcc_machine`, and `dcc_make_dnssd_subtype`.
- Internal helpers `read_string_from_popen` and `strip_bad_chars` sanitize external command output.
- Uses fixed-size buffers rather than custom structs.

## Control Flow
- The public getter functions shell out to `cc -dumpversion` and `cc -dumpmachine`.
- `read_string_from_popen` opens the command, reads one line, trims the newline, and closes the pipe.
- `dcc_make_dnssd_subtype` copies version and machine strings into bounded buffers, sanitizes them, and formats the final subtype.

## Dependencies
- Includes `hosts.h`, `zeroconf.h`, `trace.h`, and standard C library facilities.
- Relies on a working `cc` command in the runtime environment.

## Integration Points
- Pairs naturally with zeroconf-based host publication or discovery.
- The subtype builder converts raw compiler identity into a naming scheme suitable for network protocols.

## Risks
- Shelling out to `cc` adds startup cost and environment sensitivity.
- Sanitization is lossy; distinct compiler strings may collapse to the same subtype.
- Failure handling is mostly logging plus `NULL`/empty results, so downstream code must degrade cleanly.

## Test/Build Signals
- Small, side-effectful utility module with external-process dependence.
- Best validated with environment-controlled integration tests rather than pure unit tests.
