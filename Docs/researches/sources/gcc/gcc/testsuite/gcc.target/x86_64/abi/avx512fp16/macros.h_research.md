# Research: sources/gcc/gcc/testsuite/gcc.target/x86_64/abi/avx512fp16/macros.h

## Purpose
This header provides reusable assertion macros for the AVX512FP16 ABI layout tests. It packages common size, alignment, array, struct, union, and signedness sweeps so individual test files can express ABI expectations concisely.

## Important APIs/Data Structures
The main API surface is the macro set `check_size`, `check_align`, `check_align_lv`, `check_basic_struct_size_and_align`, `check_array_size_and_align`, `check_basic_union_size_and_align`, `run_signed_tests2`, `run_signed_tests3`, `check_struct_and_union3`. Of particular interest are `check_basic_struct_size_and_align`, `check_array_size_and_align`, `check_basic_union_size_and_align`, and `check_struct_and_union3`, which instantiate local objects and assert on layout properties.

## Control Flow
There is no standalone runtime entry point. When another test expands these macros, they allocate local temporaries, compute compile-time-visible sizes and alignments, and turn mismatches into assertion failures.

## Dependencies
The header assumes an `assert` macro and the relevant scalar/vector types are already available from the including translation unit. It also depends on C layout rules for structs, unions, arrays, and local-object alignment.

## Integration Points
This file is a utility layer for the fp16 ABI suite's aggregate-layout coverage. It keeps many individual tests small while ensuring that every layout assertion is expressed in a consistent way.

## Risks
Because the macros create local names and evaluate arguments directly, careless reuse or side-effecting arguments would be dangerous in a broader codebase. Here the main risk is subtler: if ABI rules change, many tests may continue to compile but assert against stale expectations encoded through these helpers.

## Test/Build Signals
The signal is indirect: tests that include this header should either compile cleanly and keep their assertions quiet or abort immediately on a layout mismatch. The breadth of the macro catalog is the intended build-time support surface.
