# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/test_bitfields.c

## Purpose
- Exercises bitfield packing and related ABI layout rules.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `passing1`, `passing2`, `passing3`, `passing4`, `passing5`, `passingU`, `main`.
- Important data structures or type shells: `RightToLeft`, `BoundaryAlignment`, `StorageUnitSharing`, `Unnamed`, `testing`, `LargerTypes`, `and`, `Allocation`.

## Control Flow
- main runs an assert-heavy sequence of ABI checks and aborts on the first mismatch.
- Most of the behavioral complexity is encoded in helper macros so the control flow stays linear.

## Dependencies
- Includes: `"defines.h"`, `"macros.h"`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.
- Aggregate layout/classification tests are brittle around padding, packed fields, and optional feature macros such as CHECK_M64_M128 or CHECK_LONG_DOUBLE.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
