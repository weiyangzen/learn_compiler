# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/complex-sign.h

## Purpose
- Provides a testsuite support fragment or compile unit consumed by other listed tests.
- The file targets complex arithmetic edge cases involving signed zero propagation.

## Important APIs/Data Structures
- Preprocessor macros: `CHECK_RES`, `ENCODE`, `CHECK_ARITH`, `CHECK_ARITH_RC`, `CHECK_ARITH_CR`.

## Control Flow
- No substantial local executable control flow is defined in this file.

## Dependencies
- Dependencies are mostly implicit through the GCC testsuite harness and the compiler features named in directives or builtins.

## Integration Points
- Integration is primarily through being compiled as a standalone testsuite unit.

## Risks
- Primary risk is semantic drift between the narrow test pattern here and future compiler canonicalization or feature evolution.

## Test/Build Signals
- No explicit `dg-*` expectations are present locally; any signals come from surrounding included tests or harness defaults.
