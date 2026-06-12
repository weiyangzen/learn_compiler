# Research: sources/cmake/Source/cmFileTimes.h

## Purpose
`cmFileTimes` declares a utility object for capturing and restoring filesystem timestamps, with richer status reporting than the simpler modification-time wrapper.

## Important APIs/Data Structures
- Constructors support empty creation or immediate `Load(fileName)`.
- `IsValid` reports whether timestamp data has been loaded.
- `Load` and `Store` return `cmsys::Status` rather than plain booleans.
- `Copy` provides one-shot timestamp copying between files.
- Internal state is hidden behind `std::unique_ptr<Times>`.

## Control Flow
The API enforces a load-then-store lifecycle. `Copy` is the convenience path for callers that do not need to retain the intermediate state object.

## Dependencies
The header depends on `cmsys::Status`, `<memory>`, and `<string>`, with a forward declaration for a Win32-only nested handle helper.

## Integration Points
This class can be used by file-copy/install code when timestamp preservation is needed as part of a broader operation. It deliberately hides platform-specific timestamp storage from callers.

## Risks
Validity is explicit and must be checked or established before `Store`. Because the header hides the underlying platform representation, semantic differences between Windows and POSIX are easy for callers to miss unless they read the implementation.

## Test/Build Signals
Tests should lock down `IsValid`, status propagation, constructor-load behavior, and `Copy` correctness. Header build risk is low.
