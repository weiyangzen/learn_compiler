# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/vec_extract-zvfh-run.c

## Purpose
This runtime harness validates _Float16 extracts across all four size classes by calling every generated extractor and comparing the returned scalar against the source lane contents.

## Important APIs/Data Structures
- Includes `vec_extract-1.c` through `vec_extract-4.c` but runs only the `_Float16` cases under a `riscv_zvfh` gate.
- `CHECK` generates one verifier per fixed-index extractor and `CHECK_VAR` generates one verifier for each variable-index extractor.
- `RUN_ALL` and `RUN_ALL_VAR` enumerate the exact type/index matrix exercised by `main`.

## Control Flow
The harness initializes a vector with predictable lane values, calls the generated extractor, and asserts that the returned scalar matches the expected lane. Variable-index checks iterate over every lane in the vector width chosen for that type.

## Dependencies
- Requires an RVV runtime target (`riscv_v` or `riscv_zvfh` depending on the file).
- Depends on the included compile-time source files for the actual extractor implementations.
- Uses `assert` rather than DejaGnu assembler scans as the primary oracle.

## Integration Points
These harnesses are the semantic counterparts to the compile-only `vec_extract-*` tests. Together they check both backend instruction selection and observable correctness.

## Risks
- A runtime pass does not guarantee the intended RVV instruction sequence; that is still delegated to the compile-only files.
- Execution requires half-precision RVV runtime support in addition to basic RVV.
- The included-source pattern means changes in any extractor body immediately affect this harness without an explicit interface boundary.

## Test/Build Signals
- `/* { dg-do run {target { riscv_zvfh } } } */`
- `/* { dg-additional-options "-std=gnu99 -Wno-pedantic" } */`
