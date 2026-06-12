# Research: sources/cmake/Modules/CPackIFWConfigureFile.cmake

## Purpose
- Provides a template expander for QtIFW-style files that replaces `%VAR%` and `%{VAR}` placeholders while preserving `@VAR@` syntax reserved for Qt Installer Framework predefined variables.

## Important APIs/Data Structures
- Exposes one macro: `cpack_ifw_configure_file(INPUT OUTPUT)`.
- Uses a working buffer `_tmp`, regex variants for `%{...}` and `%...%`, and temporary variables `_tmp_var_name` and `_tmp_var_value`.

## Control Flow
- The macro reads the input file, loops over two placeholder regex styles, repeatedly finds all current matches, and replaces each with either the matching CMake variable, an environment variable, or the empty string.
- It writes to the given absolute output path directly or resolves a relative output path against `CMAKE_CURRENT_BINARY_DIR`.
- A module-level include guard prevents redefinition.

## Dependencies
- Depends on `file(READ|WRITE)`, `string(REGEX MATCHALL|REPLACE)`, environment-variable access, and normal path handling.

## Integration Points
- Used by CPack IFW projects to prepare `.qs`, XML, or similar QtIFW templates where standard `configure_file(@ONLY)` would clobber IFW’s own `@...@` placeholders.

## Risks
- Undefined variables silently become empty strings, which is convenient but can also hide configuration mistakes.
- Recursive replacement continues until no placeholders remain, so substituted values containing placeholder syntax can trigger further expansion.

## Test/Build Signals
- Success is visible as a generated output file with `%` placeholders resolved and `@` placeholders preserved.
- There are no explicit fatal diagnostics in the macro; malformed or missing input paths fail through underlying file commands.
