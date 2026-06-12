# Research: sources/cmake/Tests/RunCMake/AutoExportDll/cppCLI.cxx

## Purpose

`cppCLI.cxx` provides a small companion implementation for the `RunCMake/AutoExportDll` tests. It supplies just enough runtime code to compile, instantiate, or reference the neighboring fixture types while keeping focus on the build-system behavior under test.

## Important APIs and Data Structures

Visible callable entry points include `cliFunction()`, `nonCliFunction()`. The direct header dependency surface is `stdio.h`, `msclr\marshal_cppstd.h`.

## Control Flow

Control flow is intentionally shallow. The file mainly defines `cliFunction()`, `nonCliFunction()`, and those routines serve as test fixtures rather than complex algorithms.

## Dependencies

The file includes external or out-of-group headers such as `stdio.h`, `msclr\marshal_cppstd.h`. The surrounding build/test contract is declared in `sources/cmake/Tests/RunCMake/AutoExportDll/CMakeLists.txt`. Execution expectations are orchestrated by `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`.

## Integration Points

The file integrates into the `RunCMake/AutoExportDll` test lane under `sources/cmake/Tests/RunCMake/AutoExportDll`. It is wired into configuration by `sources/cmake/Tests/RunCMake/AutoExportDll/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `AIXExportExplicit-build-result.txt`, `AIXExportExplicit-build-stdout.txt`, `AIXExportExplicit.cmake`, `AIXExportExplicitLib.c`, `AIXExportExplicitMain.c`, `AutoExport.cmake`.

## Risks

The file’s primary risk is accidental simplification: these test fixtures are small by design, so seemingly harmless edits can remove the exact naming, include pattern, or source-layout condition that the surrounding test depends on.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/AutoExportDll/RunCMakeTest.cmake`. For supporting translation units and headers, success mainly means the target still configures and compiles under the intended test scenario.
