# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fold_to_highpart_1.c

## Purpose
Covers folding to Neon high-part widening idioms while crossing the SVE/Neon bridge. The tests are built from `svget_neonq`, `vget_low/high_*`, widening arithmetic, and `svset_neonq_*` so the compiler can recover compact `*addl2` or `*subl2` style instructions.

## Important APIs/data structures
Visible helpers or generated entry points include sub_neon_i16_sve_bridged, svset_neonq_s16, svundef_s16, vsubq_s16, vmovl_high_s8, svget_neonq. Header dependencies visible in the file are <arm_neon.h>, <arm_neon_sve_bridge.h>, <stdint.h>. Important instruction mnemonics referenced by the checks are ssubl2.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_neon.h>, <arm_neon_sve_bridge.h>, <stdint.h>. `arm_neon.h` is used where the test crosses between Neon and SVE code generation. `arm_neon_sve_bridge.h` exposes the bridge helpers used to move values between Neon vectors and SVE vectors. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
These checks sit at the boundary between generic GCC optimizations and the AArch64 backend. They start from ordinary C loops or vector constructors, then verify that constant folding, vectorization, and final instruction selection agree on a compact SVE or Neon lowering.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width.

## Test/build signals
`dg-do`: compile. `dg-options`: none. `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
