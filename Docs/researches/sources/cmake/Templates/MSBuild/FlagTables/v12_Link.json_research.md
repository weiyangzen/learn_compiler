# Research: sources/cmake/Templates/MSBuild/FlagTables/v12_Link.json

## Purpose
This file defines the Visual Studio 2013 (`v12`) MSBuild flag table for the linker. It is the `v12` counterpart to the large `v11` linker table and carries the normalized mapping CMake uses for modern Windows link settings in that toolset generation.

## Important APIs/data structures
- The top-level JSON array contains 166 entries and 90 property names.
- Each entry follows the common schema `name`, `switch`, `comment`, `value`, and `flags`.
- Covered property families include progress reporting, forced output, hotpatching, UAC, subsystem, driver mode, LTCG, Windows metadata generation/signing, target machine, CLR modes, manifest/debug/map controls, optimization and COMDAT behavior, address/stack/heap sizing, imports/exports, library paths, versioning, entry points, and miscellaneous additional options.
- `flags` include `UserValue`, `UserRequired`, `SemicolonAppendable`, `SpaceAppendable`, `CaseInsensitive`, `Continue`, and `UserIgnored`.

## Control flow
- The file is declarative and externally interpreted.
- Parser/generator code matches switches, assigns explicit enum/default states, and appends value-bearing settings according to the `flags` metadata.
- Empty-switch entries continue to represent unset/default MSBuild property states, which matters for reproducible regeneration.

## Dependencies
- The file depends on the shared MSBuild linker option translation code.
- Semantics assume the VS 2013 linker feature set and its metadata/UAC/debug option syntax.

## Integration points
- It is a core translation asset for CMake’s `v12` Visual Studio generator when producing executables, DLLs, and other link outputs.
- Alignment with the `v11` property surface suggests CMake models linker behavior at the MSBuild property layer, then swaps tables per toolset.

## Risks
- The table is large and dense, so omissions or incorrect `flags` handling can create subtle linker misconfiguration rather than obvious failures.
- Version-specific feature support, especially around Windows metadata, makes wrong-table selection particularly risky.

## Test/build signals
- The file itself has no direct tests.
- The main downstream signals are correct linker sections in generated `.vcxproj` files and stable `v12` linker command-line reconstruction.
