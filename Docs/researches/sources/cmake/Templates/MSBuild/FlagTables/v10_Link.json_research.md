# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_Link.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for the linker. It is the most extensive `v10` tool mapping in this subset and encodes how raw link switches map into normalized MSBuild linker properties.

## Important APIs/data structures
- The file is a JSON array with 148 entries and 79 distinct property names.
- Each entry uses the common fields `name`, `switch`, `comment`, `value`, and `flags`.
- Major property groups include progress reporting, forced output, hotpatching, UAC settings, subsystem, driver mode, LTCG, target machine, CLR behavior, incremental linking, manifest generation, debug info, map files, imports/exports, COMDAT folding, optimization references, address awareness, stack/heap sizing, delay loading, default libraries, library paths, output files, versioning, entry point, and miscellaneous additional options.
- `flags` span `UserValue`, `UserRequired`, `SemicolonAppendable`, `SpaceAppendable`, `CaseInsensitive`, `Continue`, and `UserIgnored`, showing that linker options include both enumerations and payload-rich switches.

## Control flow
- The file itself is declarative.
- Consumers scan for a matching link switch and then assign or append to the corresponding MSBuild property model.
- Empty-switch entries encode default states for properties like `ShowProgress`, `SubSystem`, `Driver`, or `LinkTimeCodeGeneration`, letting the parser represent “not set” as a first-class state.

## Dependencies
- The table depends on shared JSON parsing and on CMake linker tool abstractions that understand this schema.
- Switch semantics assume the Visual Studio 2010 linker feature set.

## Integration points
- It is central to CMake’s Visual Studio generator behavior for executable and shared-library targets on `v10`.
- Property names align with MSBuild linker settings pages, making the table a translation boundary between CLI syntax and project-file XML.

## Risks
- This table is dense and stateful; collisions or ordering bugs in the consumer could mis-handle defaults, multi-value lists, or case-insensitive matching.
- Missing or incorrect entries would surface as subtle linker configuration drift rather than obvious parser crashes.
- Since many properties are version-specific, using the wrong linker table for a toolset would introduce silent capability mismatches.

## Test/build signals
- The file has no direct tests, but it is a high-value compatibility input for Visual Studio generator tests.
- Practical failure signals include malformed linker XML, lost manifest/UAC options, incorrect machine/subsystem selection, or unstable regeneration of linker command lines.
