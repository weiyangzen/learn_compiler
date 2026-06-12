# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/nofp_1.c

## Purpose
This file exercises AArch64 no-FP mode handling and diagnostic coverage. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 1 diagnostic annotation(s) rather than reusable program output. The source defines `main`. The leading non-directive comment highlights: If there are multiple -march's, the latest wins; skip the test either way. -march overrides -mcpu, so there is no possibility of conflict..

## Important APIs/data structures
Primary code-visible elements are defined functions `main`, explicit vector-typed values. Included headers: <stdarg.h>. Attributes/pragmas of interest: __vector_size__ ((8. Builtins and intrinsic-style calls: __vector_size__.

## Control flow
Control flow is intentionally secondary here: compilation reaches annotated declarations or definitions where the testsuite expects specific diagnostics, and the testcase succeeds when the compiler reports exactly those messages.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -march=armv8-a+nofp. Skip conditions are encoded directly in the source: /* { dg-skip-if "conflicting -march" { *-*-* } { "-march=*" } { "-march=*+nofp" } } */. Header dependencies visible in the file are <stdarg.h>.

## Integration points
The testcase integrates with the AArch64 backend.

## Risks
Diagnostic cases must track exact wording closely enough to catch regressions without becoming too fragile across message cleanups.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -march=armv8-a+nofp. Expected diagnostics are embedded inline: return test (2, a, b); /* { dg-error "'\\+nofp' feature modifier is incompatible with the use of vector types" } */. There are no `dg-final` scan directives; success is determined by compilation or execution outcome.
