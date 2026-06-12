# Research: sources/cmake/Tests/QtAutogen/MocOnly/main.cpp

## Purpose

`main.cpp` is the executable entry point for the `QtAutogen/MocOnly` fixture. It touches the nearby classes and generated-code paths so the build system must run the relevant moc, uic, or rcc logic and then link a runnable test binary.

## Important APIs and Data Structures

Visible callable entry points include `main()`. The direct header dependency surface is `iostream`, `IncA.hpp`, `IncB.hpp`, `StyleA.hpp`, `StyleB.hpp`, `CfgDebug.hpp`, `CfgOther.hpp`.

## Control Flow

The main control path starts at `main()`, where the executable typically instantiates or touches nearby fixture types such as `CfgDebug.cpp`, `CfgDebug.hpp`, `CfgOther.cpp`, `CfgOther.hpp` to force the relevant AUTOGEN, RCC, or UIC code path to run.

## Dependencies

Direct in-scope includes resolve to `IncA.hpp`, `IncB.hpp`, `StyleA.hpp`, `StyleB.hpp`, `CfgDebug.hpp`, `CfgOther.hpp`. The surrounding build/test contract is declared in `sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt`.

## Integration Points

The file integrates into the `QtAutogen/MocOnly` test lane under `sources/cmake/Tests/QtAutogen/MocOnly`. It is wired into configuration by `sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt`. It relies on companion fixtures in the same directory, notably `CMakeLists.txt`, `CfgDebug.cpp`, `CfgDebug.hpp`, `CfgOther.cpp`, `CfgOther.hpp`, `IncA.cpp`.

## Risks

The file’s primary risk is accidental simplification: these test fixtures are small by design, so seemingly harmless edits can remove the exact naming, include pattern, or source-layout condition that the surrounding test depends on.

## Test/Build Signals

The file is built or staged through `sources/cmake/Tests/QtAutogen/MocOnly/CMakeLists.txt`. For source files with `main()`, a successful compile and executable run prove the generated code was linked correctly.
