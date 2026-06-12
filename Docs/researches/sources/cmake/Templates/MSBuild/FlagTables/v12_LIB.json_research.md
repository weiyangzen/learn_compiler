# Research: sources/cmake/Templates/MSBuild/FlagTables/v12_LIB.json

## Purpose
This file defines the Visual Studio 2013 (`v12`) MSBuild flag table for the static librarian. It provides the `v12` version of the library-tool option mapping used by CMake’s MSBuild support.

## Important APIs/data structures
- The file is a JSON array with 39 entries over 17 properties.
- Each entry uses the shared `name`, `switch`, `comment`, `value`, and `flags` format.
- Mapped properties include error reporting, machine target, subsystem, no-logo, default library suppression, warning severity, verbose mode, LTCG, library directories, ignored defaults, exports, removed objects, output/module-definition files, forced symbols, display library, and library name.
- `flags` are `UserValue` and `SemicolonAppendable`.

## Control flow
- The file has no runtime logic.
- Consumers match librarian switches and populate normalized MSBuild librarian properties, appending list-valued items where necessary.

## Dependencies
- It depends on the shared flag-table parser and on `v12` Visual Studio librarian semantics.

## Integration points
- It participates in CMake’s generation of static library targets for the `v12` MSBuild generator.
- Property overlap with linker settings helps maintain consistent Windows binary configuration across archive and final link stages.

## Risks
- Duplicate versioned tables can diverge unintentionally during maintenance.
- Misinterpreting appendable fields would directly affect library search and symbol-resolution behavior.

## Test/build signals
- No tests are embedded here.
- Correct static-library project generation and resulting `lib.exe` invocations are the relevant downstream signals.
