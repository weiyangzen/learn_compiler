# Research: sources/gcc/gcc/testsuite/gcc.target/i386/builtin-memmove-4a.c

## Purpose
This file checks GCC's x86 builtin `memmove` expansion strategy for one tuned configuration. The test relies on exact code-shape expectations so backend changes in vector width selection, overlap handling, or inline string-op thresholds are visible.

## Important APIs/Data Structures
- Functions defined: `gcc_memmove`
- Builtins/intrinsics touched: `__builtin_memmove`
- Preprocessor surface: `gcc_memmove`

## Control Flow
The file centers on a single function body, `gcc_memmove`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Compiler options: `-O2 -mno-avx -msse2 -mtune=generic -minline-all-stringops`
- Target gating: `/* { dg-final { check-function-bodies "**" "" "" { target { lp64 } } {^\t?\.} } } */`
- Key macros/config: `gcc_memmove`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- It exercises x86-specific interfaces such as `__builtin_memmove`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mno-avx -msse2 -mtune=generic -minline-all-stringops`
- Final checks: `/* { dg-final { check-function-bodies "**" "" "" { target { lp64 } } {^\t?\.} } } */`
