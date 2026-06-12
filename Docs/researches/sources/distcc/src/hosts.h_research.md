# Research: sources/distcc/src/hosts.h

## Purpose
- Defines the host-description structure and the public API for obtaining and interpreting distcc host lists.

## Important APIs/Data Structures
- `struct dcc_hostdef` is the key data structure, holding mode, user, hostname, port, SSH command, liveness flag, slot count, original host-spec text, protocol version, compression mode, preprocess location, optional auth fields, and a `next` link.
- Exports `dcc_hostdef_local` and `dcc_hostdef_local_cpp` as static localhost definitions.
- Declares `dcc_get_hostlist`, `dcc_free_hostdef`, `dcc_get_features_from_protover`, `dcc_get_protover_from_features`, and `dcc_parse_hosts_file`.

## Control Flow
- Header only. The implied lifecycle is parse/load hosts, consume linked `dcc_hostdef` entries during scheduling, then free them.

## Dependencies
- Assumes enums such as `dcc_protover`, `dcc_compress`, and `dcc_cpp_where` are defined before inclusion.
- The implementation side is split between `hosts.c`, `hostfile.c`, and `lock.c`.

## Integration Points
- This is the shared contract for host parsing, remote compilation, lock management, and diagnostic output.
- Localhost singleton definitions are consumed where distcc needs synthetic local execution targets.

## Risks
- Heavy reliance on external enum declarations makes include ordering important.
- Because all strings are heap-owned, callers must respect allocation and cleanup conventions.

## Test/Build Signals
- This header is effectively core configuration ABI for the listed distcc subset.
- Any struct layout drift has wide downstream impact across parsing, scheduling, and monitoring tools.
