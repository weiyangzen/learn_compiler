# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dup_neonq_bf16.c

## Purpose
Checks the SVE/NEON bridge intrinsic coverage in `dup_neonq_bf16.c`. The file verifies that `svdup_neonq_bf16` duplicates lane 0 of a NEON quad object of type `bfloat16x8_t` across each SVE quad chunk with a single `dup z?.q, z?.q[0]`.

## Important APIs/data structures
Uses `svdup_neonq_bf16` and overloaded `svdup_neonq` via `TEST_DUP_NEONQ`. The key data relationship is a fixed-width NEON vector input widened into an SVE vector whose 128-bit segments all repeat the NEON payload.

## Control flow
There are three tiny wrappers that vary only in destination register pressure: result returned in `z0`, in-place on `z4`, and into `z5`. This catches accidental extra moves or failure to preserve the bridge operation when source and destination registers differ.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. `test_sve_acle.h` also pulls in `<arm_neon_sve_bridge.h>`, which is the functional header dependency that exposes these bridge intrinsics.

## Integration points
These files sit at the seam between NEON fixed-width types and SVE scalable vectors. They are important because the bridge intrinsics are not regular SVE arithmetic and therefore depend on dedicated frontend and backend support.

## Risks
Bridge operations can regress if NEON/SVE type mapping changes, if segment duplication stops using the dedicated `dup ... .q[0]` form, or if register allocation introduces redundant moves in non-`z0` destinations.

## Test/build signals
DejaGNU compile-only asm test. A pass means all three wrappers match the expected `dup`-based body.
