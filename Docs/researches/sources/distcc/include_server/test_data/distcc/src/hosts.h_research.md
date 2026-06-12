# Research: sources/distcc/include_server/test_data/distcc/src/hosts.h

## Purpose
Defines the host-selection data structure and parsing/feature-mapping APIs used by distcc to choose execution targets.

## Important APIs/Data Structures
- `struct dcc_hostdef`: linked-list node carrying mode, user, hostname, port, SSH command, up/down status, slot count, original host spec, protocol version, compression mode, and cpp location.
- Globals `dcc_hostdef_local` and `dcc_hostdef_local_cpp`.
- APIs: `dcc_get_hostlist`, `dcc_free_hostdef`, `dcc_get_features_from_protover`, `dcc_get_protover_from_features`, `dcc_parse_hosts_file`.

## Control Flow
At runtime, callers obtain or parse a host list, inspect per-host capabilities, and traverse the linked structure to schedule work.

## Dependencies
Relies on `enum dcc_protover`, `enum dcc_compress`, and `enum dcc_cpp_where` from `distcc.h`.

## Integration Points
`distcc.c` includes this header, and build/remote-execution code uses `struct dcc_hostdef` to carry scheduling and protocol decisions.

## Risks
The struct mixes transport, scheduling, and protocol concerns. A parser or serializer that assumes simpler host data can miss important fields like `cpp_where` or `compr`.

## Test/Build Signals
This header is useful fixture input because it combines nested enums, pointer-linked structures, comments documenting semantics, and cross-header enum references.
