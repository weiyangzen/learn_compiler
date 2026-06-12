# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_LIB.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for the static library manager (`LIB`). It maps librarian command-line switches to MSBuild property/value pairs.

## Important APIs/data structures
- The top-level JSON array has 39 entries covering 17 distinct properties.
- Each entry follows the shared schema `name`, `switch`, `comment`, `value`, `flags`.
- Main property families include error reporting, target machine, subsystem, startup banner suppression, default library suppression, warning-as-error mode, verbosity, link-time code generation, additional library directories, ignored default libraries, exports/removals, output file, module definition file, forced symbol references, display library, and logical name.
- `flags` are limited to `UserValue` and `SemicolonAppendable`, which fits path lists and symbol/library collections.

## Control flow
- The table is static lookup data.
- Consuming code matches switches such as `MACHINE:ARM`, `NODEFAULTLIB`, `WX`, `LTCG`, or `OUT:` and then populates the corresponding MSBuild librarian properties.
- List-valued switches rely on append semantics rather than single-choice replacement.

## Dependencies
- The file depends on the common MSBuild flag-table interpretation layer.
- Semantics assume the Microsoft librarian syntax used by VS 2010 toolchains.

## Integration points
- It integrates with Visual Studio project generation for static libraries, especially where CMake needs to preserve librarian settings across configure/generate cycles.
- Shared property naming with the linker table suggests downstream project model alignment between archive and link stages.

## Risks
- The property set is much smaller than the linker table, so unsupported librarian switches would need fallback handling elsewhere.
- If `SemicolonAppendable` collections are mishandled, default-library suppression and additional directory lists can be silently corrupted.

## Test/build signals
- The file contains no executable tests.
- Its correctness is indirectly signaled by stable `.vcxproj` librarian settings and matching `lib.exe` command lines for `v10` static library targets.
