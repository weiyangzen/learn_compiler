# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/macros.h

## Purpose
- Provides the assert-based helper macros that most layout tests expand inside main.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `check_size`, `check_array_size_and_align`, `check_basic_union_size_and_align`.
- Important data structures or type shells: `_str`, `and`, `_union`, `of`, `_uni`.
- Locally defined macros/constants include `check_size`, `check_align`, `check_align_lv`, `check_basic_struct_size_and_align`, `check_array_size_and_align`, `check_basic_union_size_and_align`, `run_signed_tests2`, `run_signed_tests3`.

## Control Flow
- This header is declarative: later test translation units include it and expand its constants or helper macros inside their own main functions.
- There is no standalone runtime path here; the control effect is conditional compilation and preprocessor expansion.

## Dependencies
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
