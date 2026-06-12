# Research: sources/gcc/gcc/ada/gsocket.h

## Purpose

`gsocket.h` is a portability header that normalizes socket support for GNAT across many operating systems. It decides whether sockets are available at all, selects the right platform headers, patches missing constants/macros, standardizes shutdown/error names on Windows, and exposes capability macros that higher-level Ada socket code can test.

## Important APIs/data structures

- Feature gate:
  - `HAVE_SOCKETS` is defined or undefined depending on unsupported targets such as `VTHREADS`, `__PikeOS__`, and `__DJGPP__`
- Platform normalization macros:
  - `_XOPEN_SOURCE_EXTENDED`, `BSD_COMP`, `_ALL_SOURCE`
  - `SHUT_RD`, `SHUT_WR`, `SHUT_RDWR`
  - `IPV6_ADD_MEMBERSHIP`, `IPV6_DROP_MEMBERSHIP`
  - `FD_SETSIZE`
- Windows error remapping:
  - many POSIX-style names (`EACCES`, `ECONNRESET`, `EWOULDBLOCK`, etc.) are remapped to `WSA*` constants under MinGW
- NetDB/threading capability macros:
  - `HAVE_THREAD_SAFE_GETxxxBYyyy`
  - `HAVE_GETxxxBYyyy_R`
  - derived `Need_Netdb_Buffer`
  - derived `Need_Netdb_Lock`
- Address-family capability helpers:
  - `Has_Sockaddr_Len`
  - `HAVE_INET_PTON`
  - `HAVE_INET_NTOP`

## Control flow

- The header is entirely preprocessor-driven.
- First branch: disable sockets on known unsupported targets, otherwise define `HAVE_SOCKETS`.
- Next, before any system header inclusion, platform knobs such as `_XOPEN_SOURCE_EXTENDED` and `FD_SETSIZE` are set so later includes expose the desired APIs.
- It then enters target-specific include blocks:
  - VxWorks: include OS headers, patch `bzero`/membership/shutdown definitions
  - WinNT/MinGW: include Winsock headers, remap error constants, redefine shutdown constants, include `windows.h`
  - VMS: enlarge `FD_SETSIZE` and include DEC-specific networking headers when available
  - generic POSIX/Unix-like systems: include sockets, netdb, ioctl, and unistd headers
  - Android: add `sys/select.h`
- Finally, it derives higher-level capability macros describing whether netdb calls are thread-safe or require caller-managed buffers/locking.

## Dependencies

- Heavy dependence on target predefines such as `WINNT`, `__MINGW32__`, `VMS`, `__vxworks`, `__ANDROID__`, `__linux__`, `__GLIBC__`, `__FreeBSD__`, `__APPLE__`
- OS-specific system headers:
  - Winsock2 / ws2tcpip / windows
  - POSIX socket stack headers
  - VxWorks networking headers
  - VMS networking headers
- Compile-time assumptions about `struct sockaddr_in`, `select`, and legacy `gethostby*` / `getservby*` families

## Integration points

- Designed to be included by GNAT socket runtime sources, especially code that wraps BSD sockets for Ada.
- Exposes abstraction macros (`Need_Netdb_Buffer`, `Need_Netdb_Lock`) that direct the synchronization and scratch-buffer policy of higher-level socket implementation files.
- Serves as the shared boundary between Ada runtime code and platform C networking APIs.

## Risks

- Preprocessor-order sensitivity is explicit: the header warns that no system header may be included before this point because `FD_SETSIZE` and related knobs must be set first.
- It relies on many legacy APIs and target-specific quirks; platform drift can invalidate assumptions without obvious compiler errors.
- Windows errno remapping is broad and global, so include-order or macro-collision issues are plausible.
- Capability detection for netdb functions is conservative but coarse; subtle libc behavior changes could still require different locking/buffer rules.
- Unsupported targets are excluded via macros rather than richer stubs, so downstream code must consistently honor `HAVE_SOCKETS`.

## Test/build signals

- Build signals:
  - compilation success depends on selecting the correct platform branch and available headers
  - misuse often shows up as missing macros, duplicate macro definitions, or incompatible header ordering
- Behavioral signals:
  - downstream code should see consistent errno names and shutdown constants on Windows
  - socket wrappers should branch on `Need_Netdb_Buffer`/`Need_Netdb_Lock` to choose reentrant or locked lookup paths
  - `HAVE_INET_PTON` / `HAVE_INET_NTOP` advertise whether modern address conversion APIs are expected
- There are no tests in the header itself. Validation is indirect through successful runtime/socket library builds and platform-specific networking regression coverage.
