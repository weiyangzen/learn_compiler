# Research: sources/cmake/Source/bindexplib.h

## Purpose
Declares the small interface for collecting export symbols and writing a `.def` file.

## Important APIs/Data Structures
- Class `bindexplib` stores `Symbols`, `DataSymbols`, and configurable `NmPath`.
- Public API is `AddDefinitionFile`, `AddObjectFile`, `WriteFile`, and `SetNmPath`.
- Constructor defaults `NmPath` to `"nm"`.

## Control Flow
The header exposes an accumulate-then-write workflow: feed object or definition files into the instance, optionally override the `nm` executable, then emit the merged export file.

## Dependencies
- Includes `<cstdio>`, `<set>`, and `<string>`, plus `cmConfigure.h`.

## Integration Points
Paired with `bindexplib.cxx` and intended for build support code that needs a programmatic way to generate export-definition files.

## Risks
The interface is intentionally minimal, so all symbol classification policy is hidden in the implementation. Callers cannot inspect intermediate parse state beyond the final written file.

## Test/Build Signals
Header compilation is straightforward; the meaningful signals come from end-to-end export generation using the implementation on representative object files.
