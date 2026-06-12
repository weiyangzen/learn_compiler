# Research: sources/cmake/Source/kwsys/Status.cxx

## Purpose
This file provides stringification and convenience constructors for the kwsys `Status` type. It bridges platform-specific error sources (`errno` on POSIX, `GetLastError` on Windows) into a unified status object and human-readable message.

## Important APIs/data structures
- `Status Status::POSIX_errno()`: builds a `Status` from the current global `errno`.
- `Status Status::Windows_GetLastError()`: Windows-only helper that captures `GetLastError()`.
- `std::string Status::GetString() const`: converts the stored status to text.
- Internal data used from `Status.hxx` but not defined here:
  - `Kind_` discriminant with at least `Success`, `POSIX`, and `Windows`
  - payload fields `POSIX_` and `Windows_`

## Control flow
`POSIX_errno()` is a trivial adapter returning `Status::POSIX(errno)`. On Windows, `Windows_GetLastError()` similarly returns `Status::Windows(GetLastError())`.

`GetString()` switches on `Kind_`:
- `Success` returns the literal `"Success"`.
- `POSIX` returns `strerror(this->POSIX_)`.
- `Windows` uses `FormatMessageW` with system-message flags, converts the resulting wide string through `kwsys::Encoding::ToNarrow`, frees the system buffer with `LocalFree`, and returns the converted string.
- Any unknown kind falls through to an empty string.

## Dependencies
- kwsys headers: `Status.hxx`, `Encoding.hxx`, `kwsysPrivate.h`.
- Standard library: `<cerrno>`, `<cstring>`, `<string>`.
- Windows-only dependency on `windows.h`, `FormatMessageW`, `GetLastError`, and `LocalFree`.

## Integration points
- The file is a leaf implementation for the `Status` abstraction likely used by other kwsys code that wants to return structured success/error values rather than raw integers.
- `Encoding::ToNarrow` is the integration point that ensures Windows system messages become narrow strings usable by the rest of the codebase.
- Because `POSIX_errno()` reads `errno` at call time, callers must invoke it immediately after the failing operation.

## Risks
- `strerror` may use shared static storage and is locale-dependent; concurrent or repeated calls elsewhere can affect message stability.
- The Windows formatting path does not guard against `FormatMessageW` failure beyond passing a potentially null pointer into `Encoding::ToNarrow`, so correctness depends on `Encoding::ToNarrow` tolerating null input or on upstream `Status` usage patterns.
- Unknown `Kind_` values produce an empty string, which can hide corruption or unsupported status categories.

## Test/build signals
- The source is intentionally small and thin, so confidence mostly comes from consumers exercising both POSIX and Windows error formatting in integration builds.
- Presence of both `errno` and Win32 error capture helpers signals that cross-platform consistency of user-facing diagnostics is part of the API contract.
