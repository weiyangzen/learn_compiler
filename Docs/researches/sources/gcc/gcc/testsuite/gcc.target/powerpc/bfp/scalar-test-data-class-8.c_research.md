# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-test-data-class-8.c

## Purpose
This compile-only test verifies that `scalar_test_data_class` expands to the expected Power9 scalar classification instruction.

## Important APIs/Data Structures
- Defined entry points: `test_data_class`.
- Key builtins/intrinsics: `scalar_test_data_class`.
- Data layout notes: 128-bit scalar or vector forms are part of the coverage surface.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`, `stdbool.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"xststdcqp"`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"xststdcqp"`
