# Research: sources/gcc/gcc/testsuite/c-c++-common/substring-location-PR-87721.c

## Purpose
- Provides a testsuite support fragment or compile unit consumed by other listed tests.
- The file targets diagnostic/source-location stability, including previously reported ICE conditions.

## Important APIs/Data Structures
- Locally defined functions: `testPasswordStore1`.
- Preprocessor macros: `DBG_ERROR`.
- Compiler builtins exercised directly: `__builtin_snprintf`.

## Control Flow
- Local function flow summary: `testPasswordStore1`: calls `DBG_ERROR`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- Integration is primarily through being compiled as a standalone testsuite unit.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- No explicit `dg-*` expectations are present locally; any signals come from surrounding included tests or harness defaults.
