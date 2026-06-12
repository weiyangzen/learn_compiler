# Research: sources/gcc/libffi/testsuite/libffi.bhaible/alignof.h

## Purpose
Portable alignment helper header used by the BHAIBLE tests to reason about ABI-dependent layout rules without requiring modern `alignof` support everywhere.

## Important APIs/Data Structures
- `alignof_slot(type)` computes field alignment by embedding `type` as the second member of a synthetic struct and applying `offsetof`.
- `alignof_type` resolves to compiler intrinsic `__alignof__` when available, otherwise falls back to `alignof_slot`.
- A C++ template form is provided so the helper works in both C and C++.

## Control Flow
- Includes `<stddef.h>` for `offsetof`.
- Chooses the C++ or C implementation of `alignof_slot`.
- Chooses intrinsic vs fallback alignment computation based on compiler feature macros.

## Dependencies
- Compiler support for either `offsetof` or vendor alignment intrinsics.
- ABI behavior of structure layout, which is exactly what the macro is probing.

## Integration Points
- Included by `test-call.c` and used indirectly by the testcases to describe structure layout expectations.
- Bridges old compiler environments that may lack `_Alignof` or `<stdalign.h>`.

## Risks
- The comments explicitly note historical compiler bugs around enum-constant use.
- `alignof_slot` reflects field alignment in a struct, which can differ from preferred standalone object alignment on some ABIs.
- This header intentionally encodes compiler- and ABI-specific behavior; “portability” here means predictable probing, not uniform values.

## Test/Build Signals
- The file itself is a support artifact rather than an executable test, but its use signals that the BHAIBLE suite validates ABI layout subtleties.
- The fallback logic indicates the suite is designed to run on older or non-GNU compilers.
