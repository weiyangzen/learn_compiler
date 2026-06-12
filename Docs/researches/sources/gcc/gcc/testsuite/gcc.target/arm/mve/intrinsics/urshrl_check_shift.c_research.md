# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/urshrl_check_shift.c

## Purpose
This compile-only test validates that GCC accepts and lowers urshrl to the intended MVE instruction sequence.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `urshrl`; named functions: `foo`, `foo1`.

## Control flow
The file is mostly declarative, centered on `foo`, `foo1`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention arm_v8_1m_mve.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; it exercises ACLE entry points like `urshrl`.

## Risks
Key risks are that diagnostic text expectations can fail if wording or source locations change even when semantics remain correct.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses none. Expected diagnostics count: 2 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
