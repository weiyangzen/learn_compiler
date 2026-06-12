# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-aligned-2.c

## Purpose
This compile-only regression test checks function alignment validation at the low end of the range. It verifies that alignment zero is rejected with a warning, powers of two are accepted, and a non-power-of-two alignment produces an error.

## Important APIs/Data Structures
- `Macro `ALIGN(n)` applied to functions `f0` through `f4`.`
- `Static assertions using `__alignof__` to confirm accepted alignments.`
- `One warning case for zero alignment and one error case for non-power-of-two alignment 3.`

## Control Flow
The file declares five functions with different requested alignments and then uses `_Static_assert` to inspect the resulting accepted alignments. The testcase also expects specific diagnostics on the bad requests.

## Dependencies
Important harness options: `dg-options "-Wno-pedantic" `.

## Integration Points
It connects the `aligned` attribute parser with GCC's function-declaration layout rules. The opening source comment frames the testcase as: PR c/88172 - attribute aligned of zero silently accepted but ignored Verify that valid alignment on functions is accepted for all targets and that alignment of zero is ignored with a warning. { dg-do compile } { dg-options "-Wno-pedantic" }.

## Risks
Alignment validation can drift between object and function contexts. This file catches cases where invalid values are silently accepted or misdiagnosed.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 1 expected error annotation(s), 1 expected warning annotation(s).
