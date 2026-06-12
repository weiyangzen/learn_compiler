# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/attr-persistent-main.inc

## Purpose
- Provides a testsuite support fragment or compile unit consumed by other listed tests.
- The file targets section-placement attributes and the resulting runtime/linker-visible behavior.

## Important APIs/Data Structures
- Locally defined functions: `VMA`, `main`.
- Compiler builtins exercised directly: `__builtin_abort`, `__builtin_exit`.
- Attributes appear in the source, including `noreturn`, `persistent`.

## Control Flow
- Local function flow summary: `VMA`: for x2; calls `_start`, `__attribute__`. `main`: if x4; for x1; switch x1; aborts on mismatch; terminates via `exit`; calls `__builtin_abort`, `__builtin_exit`, `_start`.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- Integration is primarily through being compiled as a standalone testsuite unit.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- No explicit `dg-*` expectations are present locally; any signals come from surrounding included tests or harness defaults.
