# Research: sources/cmake/Source/kwsys/testStatus.cxx

## Purpose
`testStatus.cxx` verifies the semantics of `kwsys::Status` for success, POSIX-error, and Windows-error states.

## Important APIs/Data Structures
It exercises `kwsys::Status`, its `Kind` enum, boolean conversion, `IsSuccess`, `GetPOSIX`, `GetWindows`, `GetString`, `Status::Success`, `Status::POSIX`, `Status::POSIX_errno`, `Status::Windows`, and `Status::Windows_GetLastError`.

## Control Flow
The test creates and reassigns a `Status` object through several constructors, checking that kind, truthiness, numeric payload, and string representation all match expectations. On Windows it also drives the `GetLastError` path by setting known error codes.

## Dependencies
The source depends on `Status.hxx`, `<cerrno>`, `<iostream>`, and `<windows.h>` on Windows.

## Integration Points
`SystemTools.cxx` returns `Status` extensively for filesystem and environment operations, so this test validates the basic contract that many other kwsys components rely on for error propagation.

## Risks
Stringification behavior is intentionally weakly specified in one place, only checking for non-empty strings on error kinds. Changes to truthiness or kind mapping would be more serious because many callers treat `Status` as a boolean success token.

## Test/Build Signals
The executable returns non-zero if any constructor, accessor, boolean conversion, errno capture, or Windows last-error capture deviates from the expected contract.
