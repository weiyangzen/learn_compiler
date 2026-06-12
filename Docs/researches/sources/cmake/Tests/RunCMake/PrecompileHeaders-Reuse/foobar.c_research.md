# Research: sources/cmake/Tests/RunCMake/PrecompileHeaders-Reuse/foobar.c

## Purpose
Compiled source fixture for the `PrecompileHeaders-Reuse` suite. It is intentionally small so the surrounding CMake case can isolate generator, property, or language-support behavior without unrelated application logic.

## Important APIs/Data Structures
- Symbols/declarations present: `main`
- Included headers/modules: `bar.h`, `foo.h`, `foo2.h`

## Control Flow
- Runtime control flow is minimal and usually limited to one or two tiny functions that allow the CMake case to verify compilation, linking, or include propagation.

## Dependencies
- It depends on the case-specific CMake script that adds it to a target and on the suite `CMakeLists.txt`/`RunCMakeTest.cmake` driver when those files are listed.
- Direct source-level dependencies: `bar.h`, `foo.h`, `foo2.h`
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- The file integrates through target source lists declared by sibling `.cmake` or `CMakeLists.txt` files in the same suite.

## Risks
- Because these are tiny fixtures, small edits can silently change what the harness is actually validating; even a harmless include or extra symbol may alter compiler, linker, or PCH behavior.
- Compiler-version and warning-policy differences can make a minimal probe fail in one generator or toolchain while passing elsewhere, especially in suites that assert exact diagnostics or generated command lines.

## Test/Build Signals
- Build/test signal: `foobar.c` is a .c fixture with 14 lines and 11 non-empty lines; success is usually observed through configure/build completion or paired golden output files.
- The presence of concrete symbols gives the suite something linkable or introspectable without introducing unrelated behavior.
