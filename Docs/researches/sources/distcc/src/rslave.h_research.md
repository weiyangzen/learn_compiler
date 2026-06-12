# Research: sources/distcc/src/rslave.h

## Purpose
Defines the public data structures and function prototypes for the asynchronous DNS slave helper pool.

## Important APIs/data structures
- `rslave_HOSTLEN` bounds hostname payloads and `rslave_NSLAVES` fixes the helper pool size at compile time.
- `struct rslave_s` stores request/result pipe descriptors, helper count, and child PIDs.
- `rslave_request_t` and `rslave_result_t` are fixed-size IPC payloads.
- Prototypes expose initialization, request/result I/O, and pipe fd accessors.

## Control flow
No direct runtime flow exists here. The header establishes a request/response IPC contract: caller allocates an `rslave_s`, initializes it once, writes requests, and reads results asynchronously.

## Dependencies
Only depends on `pid_t` visibility from `<unistd.h>`.

## Integration points
Any distcc component that wants helper-backed DNS can include this header without pulling in broader daemon or network stacks.

## Risks
The API surface reveals implementation constraints directly: fixed IPv4 address size, fixed hostname buffer, and fixed worker count. That makes expansion to IPv6 or dynamic scaling an ABI change.

## Test/build signals
Compile success is straightforward because the header is self-contained. Functional confidence comes from round-tripping request/result structs through `rslave.c`.
