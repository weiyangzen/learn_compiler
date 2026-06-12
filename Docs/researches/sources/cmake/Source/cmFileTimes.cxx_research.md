# Research: sources/cmake/Source/cmFileTimes.cxx

## Purpose
This file implements persistent load/store/copy operations for full file timestamps, not just modification time comparisons. It is a higher-fidelity utility than `cmFileTime`.

## Important APIs/Data Structures
- `cmFileTimes::Times` stores either Windows `FILETIME` fields or a POSIX `utimbuf`.
- `WindowsHandle` is a small RAII wrapper for `HANDLE`.
- `Load` captures timestamps from a source file into the internal `times` object.
- `Store` writes captured timestamps to a target file.
- `Copy` is a convenience wrapper that loads from one file and stores to another.

## Control Flow
`Load` either reuses or allocates a `Times` object, fills it from platform APIs, and only commits it to `this->times` on success. `Store` refuses to run if no valid timestamps are loaded and then applies the captured metadata through the platform-specific write API. `Copy` is a straightforward composition of the two.

## Dependencies
The code depends on `cmsys::Status` for rich status returns, `cmSystemTools` for Win32 extended-path handling, POSIX `stat`/`utime`, and Win32 file-time APIs.

## Integration Points
This class is a standalone utility for code that needs to preserve timestamps across file operations. It complements, rather than replaces, the lighter `cmFileTime` comparison type.

## Risks
Platform fidelity differs: Windows preserves creation, access, and write times, while POSIX stores only access and modification time through `utimbuf`. `Store` requires the destination file to exist and be writable in the appropriate way. The invalid-object error path uses `EINVAL`, which is simple but not very descriptive by itself.

## Test/Build Signals
Tests should verify successful load/store/copy on both platforms, invalid-object handling, and preservation of multiple timestamp fields where supported. Build sensitivity is high because the implementation diverges sharply between POSIX and Windows.
