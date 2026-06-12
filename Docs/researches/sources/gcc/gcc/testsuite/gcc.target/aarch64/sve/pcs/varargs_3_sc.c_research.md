# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/varargs_3_sc.c

## Purpose
This runtime file validates end-to-end retrieval of mixed SVE optional arguments with `-fstack-clash-protection` enabled. It exists to prove that real execution still sees correct values for predicates, plain vectors, tuple vectors, and tuple counts after the compiler lowers the varargs walk.

## Important APIs/Data Structures
Important APIs are `va_list`, `va_arg`, `svptrue_pat_b8`, `svindex_*`, `svcreate4`, `svcreate3`, `svcreate2`, `svget*`, and the single `callee(int foo, ...)`. The important data items are the heterogeneous optional arguments: one predicate, one `svint8_t`, one `svuint16x4_t`, one `svfloat32x3_t`, and one `svint64x2_t`.

## Control Flow
Control flow is a straightforward runtime oracle. `main` constructs known values and passes them through `callee`; `callee` retrieves them in order and compares every lane or tuple component against the expected pattern, aborting immediately on the first mismatch.

## Dependencies
Dependencies are `arm_sve.h`, `stdarg.h`, real SVE hardware support, and runtime `__builtin_abort` checks. Includes: arm_sve.h, stdarg.h. Directives: { dg-do run { target aarch64_sve_hw } }; { dg-options "-O0 -fstack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }

## Integration Points
The file integrates GCC’s varargs lowering, tuple-vector ABI support, and the runtime SVE intrinsic library view. Comparing the `_nosc` and `_sc` variants isolates whether stack-clash-protected frames perturb varargs handling.

## Risks
Because the test executes on hardware, it is less brittle than assembly regex tests but more dependent on the target environment. The stack-clash-protected variant is especially useful for catching latent frame-layout bugs that compile-only scans might miss.

## Test/Build Signals
Test signals are `dg-do run` on SVE hardware, `-O0` to keep the retrieval sequence simple, and abort-based validation of every retrieved argument. File directives: { dg-do run { target aarch64_sve_hw } }; { dg-options "-O0 -fstack-clash-protection -fno-cprop-registers -fdisable-rtl-combine -g" }

