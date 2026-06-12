# Research: sources/cmake/Source/cmTestGenerator.h

## Purpose
Declares the script generator responsible for emitting configured tests into generated CMake/CTest script fragments.

## Important APIs/Data Structures
Public methods are the constructor, destructor, `Compute`, `TestsForConfig`, and `GetTest`. Protected/private generation hooks include `GenerateCommand`, `GenerateScriptActions`, `GenerateScriptForConfig`, `GenerateScriptNoConfig`, `NeedsScriptNoConfig`, `GenerateOldStyle`, `GenerateBacktrace`, and `EvaluateCommandLineArguments`.

## Control Flow
The class fits into the `cmScriptGenerator` framework: compute generator-local context first, then emit either per-config or no-config script actions based on target/configuration properties.

## Dependencies
Depends on `cmPolicies`, `cmScriptGenerator`, and forward declarations for generator/test/backtrace classes.

## Integration Points
Instantiated by code that serializes configured tests for the generated build tree.

## Risks
The class is tightly coupled to `cmScriptGenerator` override semantics. Any change in the superclass contract could change when no-config fallback generation runs.

## Test/Build Signals
Compile-time override correctness is a key build signal. Runtime tests should verify `TestsForConfig` and the old-style/per-config split.
