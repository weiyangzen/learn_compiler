# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-4.c

## Purpose
- Checks that the address of an extern VMX vector object can be taken and converted to a scalar integral type.
- The regression target is pointer handling for vector symbols rather than vector arithmetic.

## Important APIs and Data Structures
- The only declared object is `extern vector unsigned int gn00111`.
- Function `f()` returns `(long)&gn00111`, forcing address-of and cast lowering through a vector symbol.

## Control Flow
- Control flow is a single return statement with no additional computation.
- That keeps the test focused on symbol addressability and scalar conversion.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with symbol typing and pointer-to-integer conversion for vector globals.
- It complements aggregate-address regressions like `gcc-bug-1.c` and `gcc-bug-2.c`.

## Risks
- No runtime use of the returned address is performed.
- The source only proves the compiler accepts the expression; it does not validate ABI conventions for consumers of the address.

## Test and Build Signals
- This source is structured as a compile-side regression: there is no in-file runtime oracle, so acceptance or expected diagnostics are the main signal.
- The compile-only directive makes expression acceptance the pass condition.
- GCC testsuite directives mark this translation unit as a compile-only regression.
