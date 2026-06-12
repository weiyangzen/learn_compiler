# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/ms-sysv/gen.cc

## Purpose
- Generates the combinatorial ms_abi/sysv_abi function variants and the corresponding driver code.

## Important APIs/Data Structures
- Primary functions or helpers in this file: `uncopyable`, `list_delimiter`, `get`, `reset`, `get_pos`, `arg`, `fn`, `do_test_unaligned`.
- Important data structures or type shells: `option`, `optional_regs`, `fn_variants`, `uncopyable`, `for`, `list_delimiter`, `arg`, `T`.

## Control Flow
- The generator enumerates function-variant bitmasks, legal clobber sets, and argument vectors, then prints declarations, definitions, and the do_tests driver.
- Its fn abstraction names each variant from ABI, frame-pointer/realign, alloca, varargs, sibling-call, shrink-wrap, and extra-parameter choices.

## Dependencies
- Includes: `<cstdio>`, `<cassert>`, `<vector>`, `<string>`, `<cstring>`, `<iostream>`.
- This helper is consumed by neighboring ABI tests rather than normally being run on its own.
- The code assumes an x86-64 environment and uses target-specific scalar/vector types and register-capture helpers when present.

## Integration Points
- Belongs to gcc.target/x86_64/abi, where the same baseline headers and asm wrappers are reused across many ABI classification tests.
- Its assertions or declarations feed directly into GCC testsuite pass/fail status, so failures usually indicate a calling-convention or layout regression rather than application logic breakage.

## Risks
- The test encodes the SysV x86-64 ABI quite literally, so changes in register capture helpers or target feature gating can produce widespread failures.

## Test/Build Signals
- No file-local dg-* directive; this source acts as a shared helper.
