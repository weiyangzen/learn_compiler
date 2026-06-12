# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_vrsub-run-1-u64.c
## Purpose
This file is a runtime RVV autovectorization smoke test for the scalar-against-vector `rsub` operation specialized to `uint64_t`. It does not implement the operation directly; instead it configures a macro-driven harness and then includes a shared runner that executes prepared test vectors and aborts on mismatches.

## Important APIs/Data Structures
Important compile-time bindings are `T=uint64_t` and `NAME=rsub`. `TEST_DATA` is bound to `TEST_BINARY_DATA_WRAP(T, NAME)`, which selects the predefined input/expected dataset for this specialization. `DEF_VX_BINARY_REVERSE_CASE_0_WRAP(T, -, NAME)` instantiates the test function body, and `#define TEST_RUN(T, NAME, out, in, x, n) RUN_VX_BINARY_REVERSE_CASE_0_WRAP(T, NAME, out, in, x, n)` connects the shared runner to that instantiated entry point. The operation shape is selected by the instantiated wrapper macro rather than by an in-file function body.

## Control Flow
Preprocessor configuration happens first: the file names the element type, operation, function-selection macro, and dataset. The included shared runner then iterates over each test case, invokes the generated function through `TEST_RUN`, and checks every lane against the expected result. Because this is a `dg-do run` test, success means the executable terminates normally under RVV; any data mismatch turns into an abort in the included harness.

## Dependencies
The DejaGNU driver line is `/* { dg-do run { target { riscv_v } } } */`. Key test options or gating are carried by `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */`. Source-level dependencies are the included headers `"vx_binary.h"`, `"vx_binary_data.h"`, `"vx_binary_run.h"`. The included `vx_binary.h`, `vx_binary_data.h`, and `vx_binary_run.h` are not in this work item, so their detailed behavior is inferred from the macro names used here.

## Integration Points
This source integrates with GCC's `gcc.target/riscv/rvv` testsuite as one concrete member of a larger `vx_vf` matrix that varies operation, case shape, signedness, and element width. The file-level specialization is minimal by design, so regressions here usually indicate that the compiler no longer lowers the generic `vx_binary` template correctly for this operand pattern or type.

## Risks
The file depends heavily on unlisted shared headers for semantics and datasets, so local changes that alter macro names or wrapper signatures would silently break the harness contract. Because the specialization is only `uint64_t`, it can miss bugs that appear only at other widths or signednesses unless the wider family also passes. The `--param=gpr2vr-cost=0` option biases vectorization decisions, so this test validates the intended code path under an aggressive cost model rather than under all optimization heuristics.

## Test/Build Signals
`/* { dg-do run { target { riscv_v } } } */` makes this a runtime pass/fail test on RVV-capable targets. `/* { dg-additional-options "-std=c99 --param=gpr2vr-cost=0" } */` enables C99 mode and a zero-cost vector preference for the vectorizer. The build signal is successful compile and link of the instantiated harness; the runtime signal is absence of an abort from the shared comparison loop.
