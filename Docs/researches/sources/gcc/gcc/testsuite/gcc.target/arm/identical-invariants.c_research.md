# Research: sources/gcc/gcc/testsuite/gcc.target/arm/identical-invariants.c

## Purpose
This file acts as a compile-time code-generation regression check.

## Important APIs/Data Structures
Defined functions/symbol entry points: foo.
Externally referenced calls or builtin-like entry points: foo2, foo3.

## Control Flow
The main code path is concentrated in `foo`, with the test observing how GCC lowers or executes that routine under the selected Arm configuration.
Loop constructs are present and are part of what the test is trying to preserve, optimize, or map onto target-specific instructions.
Conditional branches are explicit in the source, often to encourage a specific conditional instruction sequence, compare folding, or IT-block layout.

## Dependencies
Harness directives in play: `dg-do` x1, `dg-options` x1, `dg-final` x1.

## Integration Points
Integrates directly with GCC testsuite machinery: the source drives compilation and the dejagnu directives decide pass/fail from produced artifacts.

## Risks
The file is intentionally narrow, so it validates a specific regression signature rather than providing broad functional coverage.

## Test/Build Signals
Primary harness action: `dg-do compile { target { arm_thumb2_ok } }`.
Build knobs are encoded directly in the source via: `dg-options "-O2 -fdump-rtl-loop2_invariant "`.
There are 1 `dg-final` assertions in this file.
