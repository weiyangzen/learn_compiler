# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/m512h/test_passing_unions.c

## Purpose
This runtime ABI test checks how vector-containing unions are classified in the `AVX512FP16 m512h` sub-suite. It covers cases where the union should travel in registers because a vector member dominates classification, and cases where mixed members force stack passing.

## Important APIs/Data Structures
Important data structures are the local union definitions `struct IntegerRegisters`, `struct FloatRegisters`, `union un1`, `union un2`, `union un3`, `union un4`, `union un5`, `union un6`, `union un1h`, `union un1hf`, `union un1hh`, `union un2h`, `union un3h`, `union un4h`, `union un5h`, `union un6h`, `union un1`, `union un1`, `union un1`, `union un1`, `union un1`, `union un1`, `union un1`, `union un1`, `union un1h`, `union un1h`, `union un1h`, `union un1h`, `union un1h`, `union un1h`, `union un1h`, `union un1h`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hf`, `union un1hh`, `union un1hh`, `union un1hh`, `union un1hh`, `union un1hh`, `union un1hh`, `union un1hh`, `union un1hh`, `union un2`, `union un2`, `union un2`, `union un2`, `union un2`, `union un2`, `union un2`, `union un2`, `union un2h`, `union un2h`, `union un2h`, `union un2h`, `union un2h`, `union un2h`, `union un2h`, `union un2h`, `union un3`, `union un3`, `union un3`, `union un3`, `union un3`, `union un3`, `union un3`, `union un3`, `union un3h`, `union un3h`, `union un3h`, `union un3h`, `union un3h`, `union un3h`, `union un3h`, `union un3h`, `union un4`, `union un4h`, `union un5`, `union un5h`, `union un6`, `union un6`, `union un6`, `union un6`, `union un6`, `union un6`, `union un6`, `union un6`, `union un6h`, `union un6h`, `union un6h`, `union un6h`, `union un6h`, `union un6h`, `union un6h`, `union un6h`, `union un1`, `union un2`, `union un3`, `union un4`, `union un5`, `union un6`, `union un1h`, `union un1hf`, `union un1hh`, `union un2h`, `union un3h`, `union un4h`, `union un5h`, `union un6h`, plus the wrapped helpers `check_union_passing1, check_union_passing1h, check_union_passing1hf, check_union_passing1hh, check_union_passing2, check_union_passing2h, check_union_passing3, check_union_passing3h, check_union_passing4, check_union_passing4h, check_union_passing5, check_union_passing5h, check_union_passing6, check_union_passing6h`. The `check_union_passing*` macros that alias helpers through `WRAP_CALL` are also part of the interface.

## Control Flow
The test populates representative unions with vector payloads, loads the expected register snapshot for the register-classified cases, and calls helpers that either validate register contents or assert stack addresses for the unions that must be passed in memory. The entry point walks through each union family in turn.

## Dependencies
Dependencies include "avx512fp16-zmm-check.h", "args.h", the local ABI support header, and the snapshot assembly helper. Larger-union cases also rely on the saved stack pointer for exact placement checks.

## Integration Points
These files extend the aggregate ABI coverage beyond structs to unions, where type classification can be less obvious because multiple members alias the same storage. The tests therefore help pin down GCC's union classification logic for vector and mixed-type cases.

## Risks
Union-based tests are brittle because small changes in ABI classification rules or in how the compiler models union members can move a case between register and memory passing. Like the struct tests, any wrapper-induced stack-layout change would also break the `rsp` assertions.

## Test/Build Signals
The runtime signal is assertion success across all helper calls. Build-time cues include the paired register-check and stack-address-check helpers and the explicit union families spanning scalar, vector, and long-double mixtures.
