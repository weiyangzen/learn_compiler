# Research: sources/gcc/gcc/testsuite/gcc.dg/warn-addr-cmp.c

## Purpose
This compile-only GCC testsuite case targets a specific diagnostic path and verifies that GCC warns, suppresses, or xfails exactly where the test marks inline expectations. Warning when addr convert to bool always gives known result.

## Important APIs/Data Structures
- Named functions in the file include `test_func_cmp`, `test_func_cmp_rhs_zero`, `test_func_cmp_lhs_zero`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `test_func_cmp` is a small harness helper for this file's regression scenario.
- `test_func_cmp_rhs_zero` is a small harness helper for this file's regression scenario.
- `test_func_cmp_lhs_zero` is a small harness helper for this file's regression scenario.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-require-weak "" }`.
- Compiler features under test include `GCC attributes`.

## Integration Points
- Its integration point is GCC's diagnostic machinery: inline `dg-warning`/`dg-bogus` markers make the exact source location and warning class part of the contract.

## Risks
- Diagnostic or symbol-name wording is part of the contract, so refactoring messages or changing address-folding rules can cause false regressions.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-Waddress" }`
- Inline expectation markers: warnings=12.
