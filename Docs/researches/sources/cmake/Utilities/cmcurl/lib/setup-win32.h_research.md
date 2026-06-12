# Research: sources/cmake/Utilities/cmcurl/lib/setup-win32.h

## Purpose
This header selects and normalizes the Windows networking environment for cmcurl builds. It distinguishes between Watt-32, lwIP sockets, and native Winsock, and ensures core Windows headers and `_WIN32_WINNT` version constants are consistently available.

## Important APIs/data structures
- Stack-selection macros:
  - `USE_WATT32`
  - `USE_LWIPSOCK`
  - native `_WIN32` / `USE_WINSOCK 2`
- Platform capability definitions for alternative stacks, such as `HAVE_NETDB_H`, `RECV_TYPE_ARG*`, `SEND_TYPE_ARG*`, and `SOCKET int` in Watt-32 mode.
- Windows includes:
  - `winsock2.h`, `ws2tcpip.h`
  - `windows.h`, `winerror.h`, `tchar.h`
- Backfilled OS version constants from Vista through Windows 10.

## Control flow
The logic is entirely preprocessor-based. It first clears any previous `USE_WINSOCK`, chooses one TCP/IP stack branch, then conditionally includes Windows headers only when building for `_WIN32`. It also validates `UNICODE` and `_UNICODE` consistency before including `windows.h`.

## Dependencies
- Build-system feature macros for the selected TCP/IP stack
- Windows SDK headers when `_WIN32` is active

## Integration points
- This header shapes how later networking code in files like `select.c` interprets sockets and availability macros.
- Winsock-specific branches in other sources depend on `USE_WINSOCK` being defined here.

## Risks
- Stack selection is global for the translation unit; an incorrect branch changes many downstream assumptions.
- Mixed `UNICODE`/`_UNICODE` settings are treated as hard errors, which is correct but can surprise build setups.
- Alternative stacks redefine basic socket argument types, so downstream code must honor these macros.

## Test/build signals
- Build signals include successful inclusion of the right socket headers and correct `USE_WINSOCK` activation.
- Windows and non-Windows toolchains should both compile cleanly with this header in the include path.
