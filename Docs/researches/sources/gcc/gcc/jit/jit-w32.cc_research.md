# Research: sources/gcc/gcc/jit/jit-w32.cc

## Purpose
`jit-w32.cc` implements Windows-specific support helpers for libgccjit. Its two main responsibilities are translating Win32 error codes into readable diagnostics and creating a secure temporary directory that is accessible only to the current user, mirroring the privacy guarantees of POSIX `mkdtemp`.

## Important APIs/Data Structures
- `print_last_error()` formats `GetLastError()` through `FormatMessage` and prints the result to stderr.
- `get_TOKEN_USER_current_user()` retrieves the current process user SID by querying the process token and returns a heap-allocated `TOKEN_USER`.
- `create_directory_for_current_user(const char *path)` builds an ACL granting `GENERIC_ALL` only to the current user and creates the directory with those security attributes.
- `char *win_mkdtemp()` creates a random `libgccjit-XXXXXX`-style directory under `GetTempPath()`, retrying on collisions.
- Uses Windows security structures such as `EXPLICIT_ACCESS`, `SECURITY_DESCRIPTOR`, `SECURITY_ATTRIBUTES`, and `PACL`.

## Control Flow
Error printing is linear: read last error, call `FormatMessage`, print either the resolved message or a fallback failure notice, then free any allocated message buffer. Secure-directory creation first resolves the current user SID, then constructs an ACL and security descriptor before calling `CreateDirectoryA`. `win_mkdtemp()` gets the temp base path, validates it, checks buffer capacity, and loops up to 1000 times: generate a secure random number via `rand_s`, append a six-digit suffix, attempt secure directory creation, and retry only if the directory already exists. On success it copies the chosen path into an `XNEWVEC` buffer for the caller.

## Dependencies
- Windows platform APIs from `windows.h`, `accctrl.h`, and `aclapi.h`.
- `libiberty.h` for `XNEWVEC`.
- C runtime support such as `snprintf`, `fprintf`, and `_strerror`.
- `jit-w32.h` for exported declarations.

## Integration Points
- Called by `jit-tempdir.cc` on Windows instead of POSIX `mkdtemp`.
- Used by other Windows code paths such as `jit-result.cc` to surface loader errors through `print_last_error`.
- Encapsulates Windows-only security and temp-path behavior so the rest of libgccjit can stay platform-neutral.

## Risks
- The code is sensitive to Windows security API details; errors in ACL setup can silently weaken directory isolation or prevent directory creation.
- It uses fixed `MAX_PATH` buffers, so long temp paths are a failure mode.
- Memory ownership is manual for `TOKEN_USER`, ACL buffers, and returned path strings.
- Random-directory generation is collision-resistant but not collision-proof, so the retry loop is required and bounded.

## Test/Build Signals
- The file is a dedicated Windows build surface and will not compile on non-Windows targets.
- Runtime validation should cover secure tempdir creation, duplicate-name retry behavior, and meaningful error reporting from failing Win32 calls.
- The implementation includes explicit error messages for several failure modes, which are practical verification signals during Windows testing.
