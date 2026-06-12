# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vraddhn_high.c

## Purpose
Configures the shared high-half narrowing-add template for `vraddhn_high`, the rounded add-high narrow intrinsic that writes into the upper half of a larger destination vector while preserving an existing low half.

## Important APIs/data structures
- `INSN_NAME` and `TEST_MSG` parameterize the included `vXXXhn_high.inc` template.
- The `expected` tables define combined outputs for signed and unsigned 128-bit result vectors, where low halves come from preserved data and high halves from rounded narrowing.
- The file includes fixed-width integer headers conditionally for C/C++ compatibility.

## Control flow
1. The file declares expected vectors for each width/sign combination.
2. `vXXXhn_high.inc` is included and, by convention, supplies the executable harness: source initialization, low-half preservation, intrinsic invocation, checks, and `main`.
3. The only file-local control choice is the AArch64-only `dg-skip-if` directive.

## Dependencies
- `<arm_neon.h>`, `arm-neon-ref.h`, and `compute-ref-data.h`.
- `vXXXhn_high.inc` holds the operative logic.

## Integration points
- Complements `vraddhn.c` by covering the `*_high` combining form instead of the plain narrow result.
- Depends on the shared include template to keep behavior aligned with other high-half narrowing tests in the directory.

## Risks
- Include-driven flow hides the operational details from casual readers.
- Since only expected outputs are visible here, a mismatch can originate from low-half preservation, narrowing, or the template logic.
- Template changes can have cross-test side effects.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` restricts it to AArch64 contexts.
- Passing means the template-driven execution reproduces the exact combined vectors listed in the local `expected` tables.
