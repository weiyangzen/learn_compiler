# Research: sources/cmake/Utilities/cmlibuv/src/win/winsock.c

## Purpose
This file bootstraps libuv's Windows socket layer and implements low-level workarounds for specific winsock limitations. Its most distinctive role is bypassing parts of winsock through direct AFD/NT I/O calls when overlapped receive behavior is unreliable under completion-port optimization modes.

## Important APIs/Data Structures
- Global backend state includes `uv_tcp_non_ifs_lsp_ipv4`, `uv_tcp_non_ifs_lsp_ipv6`, `uv_addr_ip4_any_`, and `uv_addr_ip6_any_`.
- Extension lookup helpers `uv__get_acceptex_function` and `uv__get_connectex_function` resolve `AcceptEx` and `ConnectEx` pointers through `WSAIoctl`.
- `uv__winsock_init` performs `WSAStartup`, initializes unspecified-address constants, and probes provider capabilities.
- `uv__ntstatus_to_winsock_error` translates NTSTATUS results to winsock-compatible errors for direct NT I/O paths.
- Workaround entry points `uv__wsarecv_workaround`, `uv__wsarecvfrom_workaround`, and `uv__msafd_poll` use `IO_STATUS_BLOCK`, `AFD_RECV_INFO`, `AFD_RECV_DATAGRAM_INFO`, and `AFD_POLL_INFO` to call `pNtDeviceIoControlFile` directly.

## Control Flow
- Initialization begins by constructing `0.0.0.0:0` and `:::0` addresses used by `ConnectEx`-style implicit binding flows.
- Safe mode short-circuits networking setup entirely by checking `GetSystemMetrics(SM_CLEANBOOT)`.
- On normal boot, `uv__winsock_init` calls `WSAStartup`, creates dummy IPv4/IPv6 sockets, reads `SO_PROTOCOL_INFOW`, and records whether the provider exposes IFS handles. That state later decides whether certain fast paths are safe.
- The direct receive workarounds validate overlapped-only usage, populate AFD request structures, derive APC context from the tagged-event convention, call `pNtDeviceIoControlFile`, then translate completion status into winsock return codes and flags.
- `uv__msafd_poll` supports both blocking and overlapped modes. In blocking mode it creates a temporary event and waits for completion before mapping the final NTSTATUS.
- `uv__convert_to_localhost_if_unspecified` rewrites wildcard IPv4/IPv6 addresses to loopback addresses, preserving family and port while making connect targets explicit.

## Dependencies
- Standard winsock headers plus private/compatibility definitions from `winsock.h`.
- Runtime-resolved NT entry point `pNtDeviceIoControlFile` from `winapi.c`.
- Public libuv address parsers `uv_ip4_addr` and `uv_ip6_addr`.

## Integration Points
- TCP, UDP, and poll code in the Windows backend are expected to consume the initialization state, extension resolvers, and AFD workarounds defined here.
- `util.c` indirectly depends on this module because hostname support requires winsock to be initialized before `pGetHostNameW` is useful.
- The `uv_tcp_non_ifs_lsp_*` flags gate whether optimized code paths should be trusted on a given provider stack.

## Risks
- The workaround paths assume the default Microsoft AFD driver and explicitly do not support arbitrary layered service providers. That is powerful but fragile.
- Direct NT I/O is less portable than ordinary winsock calls and can break if undocumented kernel contracts change.
- The receive workarounds only support overlapped operation and no completion routine callback, so misuse returns `WSAEINVAL`.
- Error mapping is partial by construction; any unmapped NTSTATUS falls back to a generic winsock error.

## Test/Build Signals
- Successful compilation proves the vendored backend has the required private AFD declarations, but not that those code paths are valid on the current machine.
- Good runtime signals include overlapped TCP/UDP receive behavior under IOCP optimization and polling behavior on systems with and without IPv6 support.
- Provider diversity matters: machines with non-IFS LSPs, safe mode, or non-default network stacks exercise materially different branches.
