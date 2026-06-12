# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/defines.h

## Purpose
- Declares feature switches plus canonical size/alignment constants for the x86-64 ABI tests.

## Important APIs/Data Structures
- Important data structures or type shells: `dummytype`.
- Locally defined macros/constants include `DEFINED_DEFINES_H`, `CHECK_LONG_DOUBLE`, `CHECK_M64_M128`, `CHECK_COMPLEX`, `CHECK_LARGER_STRUCTS`, `CHECK_FLOAT_DOUBLE_PASSING`, `CHECK_LARGER_UNION_PASSING`, `CHECK_VARARGS`.

## Control Flow
- This header is declarative: later test translation units include it and expand its constants or helper macros inside their own main functions.
- There is no standalone runtime path here; the control effect is conditional compilation and preprocessor expansion.

## Dependencies
- Includes: `<xmmintrin.h>`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
