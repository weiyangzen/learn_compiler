# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/byte-in-either-range-1.c

## Purpose

`byte-in-either-range-1.c` exists to validate a PowerPC target-specific behavior. The file's own comments describe it as: This test should succeed on both 32- and 64-bit configurations.

## Important APIs/Data Structures

The key tested API surface is __builtin_byte_in_either_range. Important local helpers/functions are test_byte_in_either_range.

## Control Flow

There is effectively no runtime path. The file presents one minimal call site that should be rejected during front-end or target-option checking, and the DejaGnu expectation is anchored to the diagnostic attached to that line.

## Dependencies

Included headers: altivec.h. Effective-target gates: dg-require-effective-target powerpc_vsx . Option dependencies: dg-options "-mdejagnu-cpu=power8 -mvsx" .

## Integration Points

Integration is through GCC's PowerPC builtin tables and expander logic: the source uses the user-facing builtin or vector API, and the test asserts the backend lowers it to the intended ISA-specific instruction sequence or rejects it when the CPU/mode contract is not met.

## Risks

The risk surface is diagnostic churn. Backend option plumbing or builtin naming changes can alter the exact error path or wording and break the test even if the rejection remains semantically correct.

## Test/Build Signals

Primary harness mode: dg-do compile . Hardware/ABI gating: dg-require-effective-target powerpc_vsx . Compilation options: dg-options "-mdejagnu-cpu=power8 -mvsx" . Final pass/fail signals come from: return __builtin_byte_in_either_range (b, range_encoding); /* { dg-error "'__builtin_scalar_byte_in_either_range' requires" } */.
