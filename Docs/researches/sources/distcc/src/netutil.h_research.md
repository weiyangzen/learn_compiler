# Research: sources/distcc/src/netutil.h

## Purpose
- Declares small reusable socket utility functions used throughout distcc.

## Important APIs/Data Structures
- Forward-declares `struct sockaddr`.
- Exports `dcc_sockaddr_to_string`, `dcc_set_nonblocking`, `dcc_set_blocking`, `hstrerror`, and `dcc_defer_accept`.

## Control Flow
- Header only. The API suggests a typical flow of formatting peer addresses for logs and setting connection sockets into the desired blocking mode.

## Dependencies
- Self-contained except for reliance on the system `struct sockaddr` type definition in consumers.
- Implementations live mainly in `netutil.c`; `hstrerror` may be provided there conditionally.

## Integration Points
- Included by transport, monitor, and discovery code.
- Provides a narrow common layer so higher-level code does not duplicate socket-utility boilerplate.

## Risks
- The header advertises `hstrerror`, but feature-dependent implementation details can vary by platform.
- Ownership rules for the allocated string from `dcc_sockaddr_to_string` are implicit rather than documented here.

## Test/Build Signals
- Small API surface with broad inclusion footprint.
- Build failures typically indicate portability mismatches in socket-related declarations.
