# Research: sources/distcc/src/h_parsemask.c

## Purpose
- Standalone checker for network mask parsing and access-control address matching.

## Important APIs/Data Structures
- Uses `main` to call `dcc_parse_mask` and `dcc_check_address`.
- Manipulates `dcc_address_t`, `struct sockaddr_in`, and text-form IPv4 addresses.

## Control Flow
- Initializes tracing, validates CLI arguments, parses a textual mask, converts a target address with `inet_aton`, and then asks the access helper whether the address matches.
- Reports success or failure through process exit code and printed output.

## Dependencies
- Depends on unlisted `access.h` logic plus `exitcode.h`.
- Uses IPv4 socket headers and libc conversion utilities.

## Integration Points
- Acts as a debugging front end for the same address-filtering policy used by network-facing server code.

## Risks
- IPv4-only structure usage suggests limited coverage of IPv6 behavior.
- As a harness around unlisted access-control code, it documents usage more than policy details.

## Test/Build Signals
- Indicates that access-mask parsing was considered error-prone enough to merit a dedicated CLI probe.
- Useful as a regression hook for parser behavior.
