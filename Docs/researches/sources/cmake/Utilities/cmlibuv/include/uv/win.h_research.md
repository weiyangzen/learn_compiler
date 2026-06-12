# Research: sources/cmake/Utilities/cmlibuv/include/uv/win.h

## Purpose
This header defines the Windows-specific libuv ABI surface. It bridges Win32, Winsock, and libuv’s cross-platform public structs by supplying Windows-native typedefs, request/layout macros, handle-private fields, and file-open flag mappings that other compilation units depend on for binary layout correctness.

## Important APIs/Data Structures
- `uv_buf_t`, `uv_file`, `uv_os_sock_t`, `uv_os_fd_t`, `uv_thread_t`, `uv_sem_t`, `uv_mutex_t`, `uv_cond_t`, `uv_rwlock_t`, `uv_barrier_t`, `uv_key_t`, and `uv_once_t` define the Windows-side storage contracts used throughout libuv.
- `AFD_POLL_HANDLE_INFO` and `AFD_POLL_INFO` model the kernel polling payload used by fast `uv_poll_t` handling on Windows.
- `UV_LOOP_PRIVATE_FIELDS`, `UV_REQ_PRIVATE_FIELDS`, `UV_*_PRIVATE_FIELDS`, and `UV_PRIVATE_REQ_TYPES` inject Windows-only fields into public libuv handle and request structs at compile time.
- Winsock extension typedefs such as `LPFN_ACCEPTEX`, `LPFN_CONNECTEX`, `LPFN_GETACCEPTEXSOCKADDRS`, `LPFN_DISCONNECTEX`, `LPFN_TRANSMITFILE`, `LPFN_WSARECV`, and `LPFN_WSARECVFROM` expose late-bound socket capabilities used by the Windows backend.
- `UV_FS_O_*` constants map cross-platform open flags to CRT or Win32-specific values.

## Control Flow
- There is no executable control flow here; the header shapes control flow indirectly by determining struct layouts and feature availability for all Windows source files.
- Backend code expands the private-field macros into concrete handle/request objects, then relies on the exact field order and padding declared here.
- Windows socket code loads the extension-function pointers described here and stores them inside the per-handle private fields declared by this header.

## Dependencies
- System headers: `winsock2.h`, `mswsock.h`, `ws2tcpip.h`, `windows.h`, `process.h`, `signal.h`, `fcntl.h`, `sys/stat.h`, `stdint.h`.
- Internal headers: `tree.h` and `threadpool.h`.
- Compile-time feature handling depends heavily on `_WIN32_WINNT`, CRT signal definitions, and MinGW compatibility gaps.

## Integration Points
- Every Windows backend implementation that includes public libuv handle definitions depends on these macros to agree on object size and field semantics.
- Threadpool and synchronization code consume the mutex/cond/rwlock/barrier/once typedefs declared here.
- FS, TCP, UDP, pipe, TTY, async, timer, poll, getaddrinfo, getnameinfo, process, signal, and work request implementations all rely on the matching `UV_*_PRIVATE_FIELDS` expansions.

## Risks
- ABI drift is the primary risk: changing any typedef, macro-expanded field, or padding can silently break binary compatibility.
- Many fields are marked as retained for ABI compatibility; cleanup is constrained because old consumers may still depend on exact sizes.
- Several Unix-like flags and signals are emulated or stub-mapped to zero on Windows, so callers may assume semantics that do not fully exist on this platform.
- Winsock extension compatibility is partly papered over for MinGW; toolchain or SDK variation can still surface subtle build or runtime issues.

## Test/Build Signals
- The file is guarded for `_WIN32` and hard-codes `_WIN32_WINNT 0x0A00`, so it expects a modern Windows SDK baseline.
- Presence of many ABI-preservation comments indicates this header is build-critical for struct size checks across the Windows port.
- Successful builds require both CRT and Winsock headers plus the internal headers that define tree/threadpool helpers.
