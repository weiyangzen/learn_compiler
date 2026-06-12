# Research: sources/cmake/Tests/RunCMake/Win32GenEx/main.c

## Purpose
Test source file that intentionally supports two entry-point forms so the build can verify whether `WIN32_EXECUTABLE` and `USE_WIN32_MAIN` stayed aligned.

## Important APIs/Data Structures
Implements either `int WINAPI WinMain(...)` or `int main(void)` depending on the preprocessor definition `USE_WIN32_MAIN`; it therefore depends on the Windows headers implied by the Win32 subsystem case.

## Control Flow
The preprocessor selects one of two entry points at compile time. Both bodies are typically trivial; the meaningful behavior is whether the symbol matches the subsystem chosen by CMake.

## Dependencies
Depends on the compile definition set in `Win32GenEx.cmake` and on the chosen linker subsystem.

## Integration Points
Compiled into the `Win32GenEx` target for every build variant driven by the test harness.

## Risks
A mismatch between subsystem and entry point turns into a link failure, which is exactly the regression signal this file is designed to expose.

## Test/Build Signals
Successful Debug and Release links prove that the generator expression on the target property and the compile definition stayed in sync.
