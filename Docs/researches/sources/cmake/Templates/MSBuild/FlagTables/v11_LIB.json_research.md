# Research: sources/cmake/Templates/MSBuild/FlagTables/v11_LIB.json

## Purpose
This file defines the Visual Studio 2012 (`v11`) MSBuild flag table for the static librarian (`LIB`). It preserves the librarian mapping model across toolset versioning.

## Important APIs/data structures
- The JSON array contains 39 entries with 17 property names.
- Each entry uses the standard `name`/`switch`/`comment`/`value`/`flags` schema.
- Properties cover error reporting, target machine, subsystem, startup banner suppression, default-library suppression, warning treatment, verbosity, LTCG, additional library directories, ignored defaults, export/remove lists, output file, module definition file, forced symbol references, display library, and library name.
- `flags` are `UserValue` and `SemicolonAppendable`.

## Control flow
- The file contains no executable flow.
- Consumers map librarian switches into normalized property values and append lists where required.
- Since the property set matches `v10` closely, the main external control distinction is selecting the correct versioned table.

## Dependencies
- It depends on the common MSBuild flag parsing infrastructure.
- Semantics assume the `lib.exe` options associated with the VS 2012 toolset.

## Integration points
- It supports static library generation in CMake’s `v11` Visual Studio/MSBuild path.
- Shared property names with linker tables keep archive and link configuration aligned within the broader project model.

## Risks
- Duplicate versioned data raises consistency risk if fixes land in one table but not its peers.
- Incorrect list handling for libraries, directories, or symbol references would produce subtle archive-linking failures.

## Test/build signals
- There are no direct tests in the file.
- Correct static library project generation and stable librarian command lines are the effective downstream signals.
