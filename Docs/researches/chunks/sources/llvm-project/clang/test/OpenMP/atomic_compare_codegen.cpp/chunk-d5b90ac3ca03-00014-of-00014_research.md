## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is the tail of a Clang OpenMP codegen test that validates LLVM IR emitted for `#pragma omp atomic compare` style operations, especially floating-point `float`/`double` cases and failure-order `compare` lowering. It is not implementation logic; it is a FileCheck-based regression test that locks down exact IR shapes.

Important visible symbols and patterns:
- `SIMD-ONLY0` checks a scalarized IR form for functions like `dxevd`, using `alloca`, `load`, `store`, `fcmp`, conditional branches, and `phi` nodes.
- The repeated `fcmp ogt`, `fcmp olt`, and `fcmp oeq` sequences show ordered floating-point comparisons, so NaNs should fail the comparison rather than matching unordered.
- `DX`/`DV`/`DE`/`DD` are local storage slots for the tested variables: target location, captured value, expected value, and desired/replacement value.
- `CHECK-LABEL: ...fail_dxevd...` switches to the failure-path tests for compare-exchange lowering.
- `cmpxchg ptr ... <success-order> <failure-order>` is checked across many memory-order combinations, including `monotonic`, `acquire`, `release`, `acq_rel`, and `seq_cst`.
- `bitcast double` before `cmpxchg` indicates double-width compare-exchange is validated through bitwise representation, which matters for floating-point atomics.
- `__kmpc_flush` is expected around `seq_cst` cases, showing integration with OpenMP runtime semantics.
- `atomicrmw fmax` and `atomicrmw fmin` checks verify that some compare forms are optimized to native LLVM floating-point atomic RMW ops instead of CAS loops.

Dependencies and integration role:
- Depends on Clang’s OpenMP frontend lowering, LLVM IR atomic instructions, and the OpenMP runtime ABI symbol `__kmpc_flush`.
- Uses LLVM’s FileCheck conventions (`CHECK`, `SIMD-ONLY0`, `CHECK-LABEL`) to pin compiler output.
- Acts as a compiler regression barrier: if OpenMP atomic compare lowering, memory-order mapping, or floating-point atomic selection changes, this test should fail.

Risks and brittleness:
- Very sensitive to IR structure. The explicit branch/phi/store pattern means even semantics-preserving canonicalization could require test updates.
- Floating-point atomics are semantically tricky: ordered comparisons, NaN handling, and bitwise CAS behavior can regress subtly.
- Memory-order coverage is broad, but exact `cmpxchg` success/failure ordering text is brittle if the lowering strategy changes.
- Because this is a partial chunk, compile flags, RUN lines, and source-side test expressions are not visible, so only the checked IR behavior can be stated confidently.

Study notes:
- Read this as a matrix test: same operation repeated across types and memory orders.
- The `SIMD-ONLY0` block demonstrates fallback/control-flow lowering; the later `CHECK` block demonstrates true atomic lowering for failure-order compare-exchange.
- The distinction between `cmpxchg` and `atomicrmw fmax/fmin` is important: the test is verifying both conservative and optimized lowering paths.
- The repeated final `store ... -> DV` then `ret` pattern indicates capture semantics are also being verified, not just the update itself.
