# Research: sources/cmake/Utilities/cmredbg/match.cmake

## Purpose
This script is a tiny interactive regex matcher used through `cmake -P`. It reads a pattern and test content from sidecar files and reports whether the content matches the expression.

## Important APIs/Data Structures
- `file(READ ...)` to ingest `re.txt` and `content.txt`.
- `string(REGEX REPLACE "\n+$" "" ...)` to trim trailing newlines from both inputs.
- `if (haystack MATCHES "${needle}")` as the core match evaluation.
- No persistent data structures beyond the `needle` and `haystack` variables.

## Control Flow
The script first hard-fails if `re.txt` or `content.txt` is missing. It then reads both files, strips trailing newline runs so editor-saved final newlines do not affect matching, and evaluates `haystack MATCHES "${needle}"`. The script prints either `Matches!` or `NO match!` through `message()`.

## Dependencies
- Requires CMake 3.10 or newer.
- Depends on `re.txt` and `content.txt` existing in the current working directory.

## Integration Points
- Designed to be driven by `run.sh`, which continuously reruns it under `watch` while the user edits the input files.
- Can also be invoked directly with `cmake -P match.cmake`.

## Risks
- The pattern is injected directly into `MATCHES`, so malformed regex content produces CMake regex errors instead of a friendly diagnostic.
- Matching behavior is CMake regex behavior, not PCRE or POSIX shell regex behavior, which may surprise users.
- Trimming only trailing newlines means other whitespace remains significant.

## Test/Build Signals
- There is no build step beyond `cmake -P`.
- Functional validation is trivial: create `re.txt` and `content.txt`, run the script, and confirm the printed branch matches expectations.
