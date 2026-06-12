# Research: sources/cmake/Utilities/cmlibuv/src/unix/bsd-ifaddrs.c

## Purpose
This file implements `uv_interface_addresses()` for BSD-style systems using `getifaddrs()`. It converts the platform’s linked-list interface snapshot into libuv’s packed `uv_interface_address_t` array.

## Important APIs/Data Structures
- `uv_interface_addresses(uv_interface_address_t** addresses, int* count)` is the exported API.
- Internal helper `uv__ifaddr_exclude()` filters entries based on interface state, address family, and whether the caller is collecting protocol or physical-link records.
- The output is a single allocation containing both the address array and copied interface names.

## Control Flow
- The function calls `getifaddrs()`, scans once to count active IPv4/IPv6 entries and total name storage, then allocates one zeroed block.
- A second pass copies interface names, addresses, netmasks, and loopback flags into the output array.
- On platforms with `AF_LINK`/`sockaddr_dl`, a third pass matches physical-link entries by name and fills `phys_addr`.
- Filtering differs slightly across BSD families to ignore raw link-only records when building the main address list.

## Dependencies
- Internal headers: `uv.h`, `internal.h`.
- BSD networking headers: `ifaddrs.h`, `net/if.h`, and on most targets `net/if_dl.h`.
- C library: `errno.h`, `stddef.h`, `string.h`.

## Integration Points
- This file is one of several platform-specific implementations behind the common `uv_interface_addresses()` API.
- Callers that later free the result depend on it having been allocated as a single libuv heap block.

## Risks
- Interface filtering is platform-conditional and easy to get wrong, especially around `AF_LINK` versus `PF_INET` behavior.
- Physical-address matching is name-based, so unusual interface naming or duplicate alias records can complicate interpretation.

## Test/Build Signals
- The code is clearly intended for BSD-style `getifaddrs()` environments and excludes Cygwin/MSYS/GNU from the `sockaddr_dl` path.
- Use of `uv__calloc()` and explicit zeroing indicates the API expects partially missing netmask/physical-address data to remain safe to consume.
