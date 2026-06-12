# Research: sources/cmake/Templates/MSBuild/FlagTables/v10_NASM.json

## Purpose
This file defines the Visual Studio 2010 (`v10`) MSBuild flag table for NASM integration. It maps NASM command-line switches into normalized property/value entries that CMake can use inside an MSBuild-oriented model.

## Important APIs/data structures
- The top-level array contains 26 entries across 20 properties.
- Each record uses the shared fields `name`, `switch`, `comment`, `value`, and `flags`.
- Covered properties include output format selection, error reporting format, TASM-compatibility mode, debug info generation, warnings-as-errors, several warning-category toggles, listing output, generic error reporting, include paths, preprocessor definitions, undefinitions, and output format aliases.
- `flags` include `UserValue` and `SemicolonAppendable`, fitting path and macro list payloads.

## Control flow
- The file provides static mappings only.
- External consumers interpret switches like `fwin64`, `Xvc`, `g`, `Werror`, `I`, and `D` as MSBuild tool property assignments or appended collections.
- Several warning-related properties are represented as distinct booleans tied to NASM’s `w+` or `w-` style categories.

## Dependencies
- The file depends on the same MSBuild JSON loading path as the other flag tables.
- Its semantics assume a NASM tool wrapper is exposed through Visual Studio/MSBuild integration.

## Integration points
- It broadens CMake’s assembler coverage beyond MASM by supporting NASM-specific project settings in Windows builds.
- The output-format families show integration pressure between NASM’s platform-neutral formats and MSBuild’s project-centric model.

## Risks
- The table is compact and may not cover the full NASM switch surface.
- Multiple output-format aliases and warning category toggles can become inconsistent if consuming code assumes a simpler enum model.

## Test/build signals
- There are no embedded tests.
- Failures would likely surface as wrong object format selection, lost macros/include paths, or misconfigured warning handling in NASM-backed Windows targets.
