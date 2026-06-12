# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_complex_returning.c

## Purpose
- Checks how complex-valued returns are classified across integer, SSE, and x87 return channels.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `aj_f_times2`, `aj_d_times2`, `aj_ld_times2`, `main`.
- Locally defined macros/constants include `BUILD_F_COMPLEX`, `BUILD_D_COMPLEX`, `BUILD_LD_COMPLEX`.

## Control Flow
- main runs an assert-heavy sequence of ABI checks and aborts on the first mismatch.
- Most of the behavioral complexity is encoded in helper macros so the control flow stays linear.

## Dependencies
- Includes: `"defines.h"`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
