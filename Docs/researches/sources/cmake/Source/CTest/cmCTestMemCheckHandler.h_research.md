# Research: sources/cmake/Source/CTest/cmCTestMemCheckHandler.h

## Purpose
Declares the concrete CTest test handler that runs tests under memory-analysis tools and reports defects.

## Important APIs/Data Structures
Public API includes `PopulateCustomVectors()`, the constructor, and `GetDefectCount()`. Protected overrides are `PreProcessHandler()`, `PostProcessHandler()`, and `GenerateTestCommand()`. The header also defines backend enums for memory-checker style, memory-fault categories, and program status, plus state for tool paths, options, output filenames, defect strings, custom pre/post commands, and parser helpers.

## Control Flow
The declared override set makes this class a specialized `cmCTestTestHandler` that adds setup/teardown phases around ordinary test execution, modifies how individual test commands are launched, and overrides XML generation/parsing internals to produce dynamic-analysis output instead of plain test results.

## Dependencies
Depends on `cmCTestTestHandler.h`, STL string/vector support, and a forward declaration of `cmCTest`.

## Integration Points
The class sits under `cmCTestMemCheckCommand` and above the base run-test machinery. It is also a friend of `cmCTestRunTest`, showing that lower-level execution code can reach into memcheck-specific post-processing.

## Risks
The header exposes a lot of mutable state and several parallel enum spaces, which increases the chance of style/status/result mismatches as backends evolve. The distinction between standard error lists and dynamically grown warning categories is only partially visible here and can complicate maintenance.

## Test/Build Signals
Compile-time signals include correct override signatures against `cmCTestTestHandler` and consistency of enum values with parser code in the implementation. Runtime signals come from defect totals, generated XML, and correct tool command construction.
