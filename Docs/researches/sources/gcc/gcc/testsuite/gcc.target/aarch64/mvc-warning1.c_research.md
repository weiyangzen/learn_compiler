# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/mvc-warning1.c

## Purpose
This file exercises warning coverage for AArch64 `target_clones` declarations. It is a compile-mode GCC testsuite case for AArch64 whose observable result is checked through 1 diagnostic annotation(s) rather than reusable program output.

## Important APIs/data structures
Primary code-visible elements are small scalar-only helpers. The file does not rely on explicit include directives. Attributes/pragmas of interest: target_clones("default", "dotprod", "sve+sve2", target_clones("invalid1". There are no explicit GCC builtins or Arm intrinsic calls in the source body.

## Control flow
Control flow is intentionally secondary here: compilation reaches annotated declarations or definitions where the testsuite expects specific diagnostics, and the testcase succeeds when the compiler reports exactly those messages.

## Dependencies
It depends on the GCC DejaGnu harness for directive handling and on an AArch64-configured compiler/assembler pair. Key option inputs are -O0.

## Integration points
The testcase integrates with the AArch64 backend, function multiversioning / ifunc resolver emission. It checks that source-level multiversion attributes turn into the expected clone names, resolver labels, and indirect-function metadata.

## Risks
Symbol-name and resolver tests are brittle against intentional renaming of clone labels or ifunc plumbing. Diagnostic cases must track exact wording closely enough to catch regressions without becoming too fragile across message cleanups.

## Test/build signals
DejaGnu mode: `compile`. Compile/driver options: -O0. Expected diagnostics are embedded inline: int foo () { /* { dg-warning "invalid feature modifier .invalid1. in version .invalid1. for .target_clones. attribute" } */. There are no `dg-final` scan directives; success is determined by compilation or execution outcome.
