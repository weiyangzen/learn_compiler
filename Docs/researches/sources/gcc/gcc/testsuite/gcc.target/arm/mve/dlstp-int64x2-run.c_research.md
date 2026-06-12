# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/dlstp-int64x2-run.c

## Purpose
This runtime test drives the sibling DLSTP kernel through multiple tail lengths and checks that the generated MVE tail-predicated loop still computes the expected elementwise result under hardware execution.

## Important APIs/data structures
Important program-facing pieces are named functions: `main`.

## Control flow
Control enters through `main`, which repeatedly resets local buffers, calls the implementation from `dlstp-int64x2.c`, and then invokes the checker helpers for several boundary sizes to cover empty, partial, exact-width, and multi-iteration cases.

## Dependencies
Visible source dependencies are "dlstp-int64x2.c". Effective-target guards require arm_v8_1m_mve_ok, arm_mve_hw, and compile options/additional options mention arm_v8_1m_mve, -O2 -save-temps.

## Integration points
Within the testsuite, the file includes sibling test code such as `dlstp-int64x2.c`; its wrappers are exposed through `main`.

## Risks
Key risks are that runtime expectations depend on MVE-capable execution hardware or simulator support and on helper data staying in sync with the kernel.

## Test/build signals
The primary DejaGnu mode is `run`. Guards mention arm_v8_1m_mve_ok, arm_mve_hw. Final verification uses none. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
