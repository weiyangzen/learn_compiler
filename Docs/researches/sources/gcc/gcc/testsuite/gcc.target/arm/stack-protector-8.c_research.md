# Research: sources/gcc/gcc/testsuite/gcc.target/arm/stack-protector-8.c

## Purpose
This file is a GCC testsuite case for the ARM backend path. It is structured as a negative compile test around stack protector variant 8, ensuring GCC rejects invalid source patterns or intrinsic arguments with the expected diagnostic.

## Important APIs/data structures
Named globals, arrays, or local data anchors include `foo`.

## Control flow
There is little meaningful runtime control flow because the intended outcome is front-end or intrinsic diagnostic rejection during compilation.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through its `dg-*` directives. Required target capabilities include `arm_hard_vfp_ok`, `arm_arch_v7a_ok`. Build-time tuning is supplied with `"-fstack-protector-all -Os -mstack-protector-guard=tls -mtp=soft"`.

## Integration points
It integrates directly with ARM backend lowering, cost modeling, prologue/epilogue generation, literal-pool handling, ABI rules, or Thumb/VFP instruction selection depending on the feature under test.

## Risks
The main risk is silent acceptance drift: a frontend or intrinsic checker regression could start accepting an out-of-range lane, illegal operand shape, or otherwise invalid builtin call, weakening diagnostics without immediately breaking unrelated tests.

## Test/build signals
`dg-do`: `compile`. `dg-options`: `"-fstack-protector-all -Os -mstack-protector-guard=tls -mtp=soft"`. `dg-require-effective-target`: `arm_hard_vfp_ok`, `arm_arch_v7a_ok`. `dg-error` expectations: `"needs a hardware TLS register" "missing error when using TLS stack protector without hardware TLS register" { target *-*-*`.
