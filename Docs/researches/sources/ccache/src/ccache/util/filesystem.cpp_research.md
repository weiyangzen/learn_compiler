# Research: sources/ccache/src/ccache/util/filesystem.cpp
## Purpose
This file implements the one nontrivial filesystem wrapper: `util::filesystem::rename`. Its job is to provide overwrite-capable rename semantics across platforms, especially Windows toolchains with broken `std::filesystem::rename` behavior.

## Important APIs/Data Structures
The only exported function is `rename(const fs::path&, const fs::path&) -> tl::expected<void, std::error_code>`. On Windows it uses `MoveFileExA` with `MOVEFILE_REPLACE_EXISTING`.

## Control Flow
The POSIX branch simply calls `std::filesystem::rename` with an error code sink and returns an unexpected error on failure. The Windows branch bypasses the C++ wrapper and uses a native move call that can overwrite an existing target, converting `GetLastError()` via `winerror_to_errno`.

## Dependencies
It depends on `filesystem.hpp`, `wincompat.hpp`, and on Windows `win32/winerror_to_errno.h`. The standard filesystem namespace alias is local.

## Integration Points
`file.cpp` relies on this wrapper when promoting a temporary copy into place and when performing NFS-safe remove sequences. Any code needing overwrite-safe rename uses this module instead of raw `std::filesystem`.

## Risks
The Windows path uses `string()`/ANSI conversion instead of a wide-character path API, which keeps compatibility but can be sensitive to encoding. Platform mismatch in rename semantics is the exact problem this module exists to smooth over.

## Test/Build Signals
The implementation has distinct `_WIN32` and non-Windows branches and should be validated where MinGW rename behavior differs from POSIX expectations.
