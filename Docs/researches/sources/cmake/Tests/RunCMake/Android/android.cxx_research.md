# Research: sources/cmake/Tests/RunCMake/Android/android.cxx

## Purpose

`android.cxx` provides a small companion implementation for the `RunCMake/Android` tests. It supplies just enough runtime code to compile, instantiate, or reference the neighboring fixture types while keeping focus on the build-system behavior under test.

## Important APIs and Data Structures

Visible callable entry points include `main()`. The direct header dependency surface is `android.h`, `cmath`, `cstdio`, `exception`, `typeinfo`, `cxxabi.h`, `iostream`, `string`.

## Control Flow

The main control path starts at `main()`, where the executable typically instantiates or touches nearby fixture types such as `android.c`, `android.h` to force the relevant AUTOGEN, RCC, or UIC code path to run.

## Dependencies

Direct in-scope includes resolve to `android.h`. The surrounding build/test contract is declared in `sources/cmake/Tests/RunCMake/Android/CMakeLists.txt`. Execution expectations are orchestrated by `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`.

## Integration Points

The file integrates into the `RunCMake/Android` test lane under `sources/cmake/Tests/RunCMake/Android`. It is wired into configuration by `sources/cmake/Tests/RunCMake/Android/CMakeLists.txt`. Behavior is validated through the `RunCMake` script `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`. It relies on companion fixtures in the same directory, notably `BadSYSROOT-result.txt`, `BadSYSROOT-stderr.txt`, `BadSYSROOT.cmake`, `CMakeLists.txt`, `RunCMakeTest.cmake`, `android.c`.

## Risks

The file’s primary risk is accidental simplification: these test fixtures are small by design, so seemingly harmless edits can remove the exact naming, include pattern, or source-layout condition that the surrounding test depends on.

## Test/Build Signals

The strongest validation signal is the `RunCMake` harness in `sources/cmake/Tests/RunCMake/Android/RunCMakeTest.cmake`. For source files with `main()`, a successful compile and executable run prove the generated code was linked correctly.
