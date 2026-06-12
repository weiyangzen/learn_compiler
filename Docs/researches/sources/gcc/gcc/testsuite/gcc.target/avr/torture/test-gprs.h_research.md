# Research: sources/gcc/gcc/testsuite/gcc.target/avr/torture/test-gprs.h

## Purpose
This file is a shared helper/header test fixture under GCC's AVR target testsuite. The executable logic centers on save_gprs, restore_gprs, test_gprs. The filename indicates it preserves behavior for the regression tracked by `test-gprs.h`.

## Important APIs/Data Structures
`save_gprs(void)`: returns/operates as `void` and is part of the test surface.
`restore_gprs(void)`: returns/operates as `void` and is part of the test surface.
`test_gprs(u8 n, u8 regno, const void *pval, int line)`: returns/operates as `void` and is part of the test surface.
Macros of note: `XCALL`, `XCALL`, `GPRS_16_29`, `FIRST_GPR`, `GPRs_29`, `FIRST_GPR`, `GPRs_29`, `PGM`.
Typedefs present: `typedef __UINT8_TYPE__   u8`; `typedef __UINT16_TYPE__  u16`; `typedef __UINT32_TYPE__  u32`; `typedef __UINT64_TYPE__  u64`.
Global/static state used by the test: `u8 gprs[32]`; `u8 value[8]`.

## Control Flow
The header contributes shared helper code rather than owning a standalone test entry point.
There is no standalone `main`; the file defines helper routines or a single code-shape probe that the harness compiles or links.
Conditional branches are present and are part of the optimization/codegen scenario under test.
Looping constructs appear in the source, which matters because several AVR regressions are triggered only after loop lowering or combine passes.
Inline assembly participates directly in the flow, so correctness depends on GCC preserving side effects, clobbers, and calling/ISR conventions.

## Dependencies
The file has no explicit includes; it relies mostly on builtins, attributes, or raw language constructs.
Compiler builtins used: `__builtin_exit`.
The test depends on AVR inline assembly syntax and register naming staying compatible with the target backend.

## Integration Points
The file plugs into the testsuite torture machinery, meaning it is expected to survive multiple optimization settings and still preserve observable behavior.

## Risks
Primary risks: inline assembly can hide undefined assumptions about clobbers, flags, or fixed registers; torture tests can fail only at certain optimization levels, making reproduction harder if the failing option set is not preserved.

## Test/Build Signals
No explicit `dg-*` metadata appears in the file; the signal is the source body itself and whatever harness context includes it.
