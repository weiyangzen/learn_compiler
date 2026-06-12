# Research: sources/cmake/Utilities/cmcurl/lib/setup-os400.h

## Purpose
This header adapts libcurl internals to IBM OS/400 quirks. It supplies missing constants, corrects broken libc behavior, and remaps selected networking, GSSAPI, LDAP, and zlib entry points to ASCII-aware wrappers used when building libcurl on that platform.

## Important APIs/data structures
- Constant and libc fixes:
  - `NI_MAXHOST`, `NI_MAXSERV`
  - `isatty(fd)` forced to `0`
  - `puts()` remapped to a newline-correct implementation
- Wrapper remaps under `BUILDING_LIBCURL`:
  - `getaddrinfo`, `getnameinfo`
  - `gss_import_name`, `gss_display_status`, `gss_init_sec_context`, `gss_delete_sec_context`
  - LDAP entry points such as `ldap_init`, `ldap_search_s`
  - Socket calls such as `connect`, `bind`, `sendto`, `recvfrom`, `getpeername`, `getsockname`
  - Optional zlib wrapper names

## Control flow
There is no runtime control flow in this file beyond macro substitution. The practical effect is that any source including this header in an OS/400 build will call curl wrapper functions instead of raw system functions, changing linkage and argument handling without altering call sites.

## Dependencies
- OS/400 system headers: `sys/socket.h`, `netdb.h`, `gskssl.h`, `qsoasync.h`, `gssapi.h`
- `BUILDING_LIBCURL`
- Optional `HAVE_LIBZ`

## Integration points
- Included early in platform setup so the rest of libcurl code transparently uses wrapper symbols.
- Bridges platform-specific text encoding expectations into otherwise generic networking/authentication code.

## Risks
- Heavy macro remapping can make debugging symbol resolution difficult.
- Wrapper correctness is critical because many unrelated subsystems funnel through this header on OS/400.
- The `puts()` and `isatty()` overrides are global within compilation units that include this file.

## Test/build signals
- Strong build signals are successful linkage against the `Curl_*_a` and `Curl_os400_*` wrappers.
- OS/400-specific integration tests should cover DNS resolution, LDAP, GSSAPI, and text-address socket operations.
