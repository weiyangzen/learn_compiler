# Research: sources/cmake/Source/kwsys/Directory.cxx

## Purpose
`Directory.cxx` implements KWSys directory enumeration. It provides an object that loads directory entries into memory, exposes file names and derived paths, reports whether entries are directories or symlinks, and offers a static file-count helper.

## Important APIs/Data Structures
- `DirectoryInternals`:
- `Files`: vector of `FileData` entries;
- `Path`: loaded directory path.
- `FileData` stores:
- `Name` for every platform;
- `WIN32_FIND_DATAW` on Windows so directory/symlink checks can reuse the original metadata.
- Public methods:
- constructor/destructor and move support;
- `Load`;
- `GetNumberOfFiles`, `GetFile`, `GetFileName`, `GetFilePath`;
- `FileIsDirectory`, `FileIsSymlink`;
- `GetPath`, `Clear`;
- `GetNumberOfFilesInDirectory`.
- Return type `Status` gives structured POSIX/Windows error information.

## Control Flow
- `Load` clears previous state, opens the target directory through the platform-specific API, iterates entries, stores each filename, and records the directory path.
- On Windows:
- build a wildcard path ending in `*`;
- call `FindFirstFileW`/`FindNextFileW`;
- convert wide filenames to narrow strings with `Encoding::ToNarrow`;
- preserve `WIN32_FIND_DATAW` for later metadata queries.
- On POSIX:
- call `opendir`;
- iterate entries with `readdir`;
- store `d_name` strings directly;
- use `errno` to distinguish iteration failure from end-of-stream.
- `FileIsDirectory` and `FileIsSymlink` either use cached Win32 attributes or fall back to `SystemTools` path-based checks on non-Windows platforms.

## Dependencies
- Generated KWSys headers plus `Encoding.hxx` and `SystemTools.hxx`.
- Win32 API on Windows; `opendir`/`readdir`/`errno` on POSIX.
- `Status` for error propagation.

## Integration Points
- Used by higher-level utilities such as `Glob` and likely other filesystem traversal helpers in KWSys and CMake.
- Encapsulates platform quirks so callers can enumerate entries through one API.
- The static count helper is used where callers only need a size signal and not the full list object.

## Risks
- Entry order depends on the underlying directory API and is not normalized here.
- The non-Windows implementation checks directory/symlink status by composing a path and asking `SystemTools`, which can race with filesystem changes after enumeration.
- Filename encoding conversion on Windows is lossy if the chosen narrow encoding cannot represent all characters.

## Test/Build Signals
- KWSys contains directory tests elsewhere, which likely exercise `Load`, counting, and file-type classification.
- Cross-platform build and runtime testing matters because the implementation has distinct Windows and POSIX branches.
- Error-path tests around nonexistent directories and unreadable paths are important because the class exposes detailed failure text and status objects.
