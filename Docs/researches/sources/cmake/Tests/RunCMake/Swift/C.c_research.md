# Research: sources/cmake/Tests/RunCMake/Swift/C.c

## Purpose
Compiled source fixture for the `Swift` suite. It is intentionally small so the surrounding CMake case can isolate generator, property, or language-support behavior without unrelated application logic.

## Important APIs/Data Structures
- The file exposes a very small fixture surface; its important API is mainly its filename, language, and whether it compiles or links cleanly under the case-specific target settings.

## Control Flow
- There is little or no meaningful runtime control flow; the file primarily acts as a compile-time probe.

## Dependencies
- It depends on the case-specific CMake script that adds it to a target and on the suite `CMakeLists.txt`/`RunCMakeTest.cmake` driver when those files are listed.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `CMP0157-NEW-stderr.txt`, `CMP0157-NEW.cmake`, `CMP0157-OLD-build-stdout.txt`, `CMP0157-OLD.cmake`

## Integration Points
- The file integrates through target source lists declared by sibling `.cmake` or `CMakeLists.txt` files in the same suite.

## Risks
- Because these are tiny fixtures, small edits can silently change what the harness is actually validating; even a harmless include or extra symbol may alter compiler, linker, or PCH behavior.
- Compiler-version and warning-policy differences can make a minimal probe fail in one generator or toolchain while passing elsewhere, especially in suites that assert exact diagnostics or generated command lines.

## Test/Build Signals
- Build/test signal: `C.c` is a .c fixture with 0 lines and 0 non-empty lines; success is usually observed through configure/build completion or paired golden output files.
