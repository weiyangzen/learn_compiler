## `sources/llvm-project/clang/test/OpenMP/atomic_capture_codegen.cpp`
Purpose: exhaustive Clang codegen test for `#pragma omp atomic capture` lowering in C mode. It verifies how many OpenMP capture forms map to direct LLVM atomics (`atomicrmw`), CAS loops (`cmpxchg`), libatomic-style helpers (`__atomic_load`, `__atomic_compare_exchange`), runtime flushes, and register intrinsics.

Important symbols/configuration:
- `// RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, with and without `-fopenmp-version=50`, plus PCH round-trips.
- `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` asserts SIMD-only mode does not pull in OpenMP runtime/offload calls.
- Globals span `_Bool`, integer widths, FP types, complex types, vector types (`int4`, `float2`), bitfields, and a global register variable `register int rix __asm__("esp");`.
- `main()` is a dense matrix of atomic-capture examples covering pre/post inc/dec, compound assignments, block capture forms, memory-order clauses (`relaxed`, `release`, `acquire`, `acq_rel`, `seq_cst`), vector element updates, bitfield updates, complex arithmetic, and register-backed storage.

Dependencies/integration role:
- Depends on Clang `cc1`, FileCheck, LLVM IR atomic ops, OpenMP parsing/lowering, and target-specific x86_64 Darwin data layout details.
- Validates front-end lowering choices for OpenMP capture semantics across scalar, aggregate-like, and awkward storage cases.
- Confirms OpenMP 5.0 `seq_cst` emits `__kmpc_flush` in checked cases.

Risks:
- Highly brittle to IR-shape changes: many checks pin exact op kinds, temp patterns, and memory orderings.
- Target-sensitive cases rely on `x86_fp80`, `i128`, packed layout, and the `"esp"` register choice.
- Some complex-number blocks intentionally skip arithmetic detail checks, so regressions inside the calculation sequence could evade detection if ABI/helper usage stays similar.

Study notes:
- Direct `atomicrmw` is used when LLVM has a matching primitive op; otherwise Clang synthesizes CAS retry loops.
- Complex values and non-native widths often fall back to `__atomic_*` helpers.
- Bitfield/vector coverage is especially useful for understanding how Clang atomically updates subobject storage via load-mask-insert-CAS patterns.

## `sources/llvm-project/clang/test/OpenMP/atomic_codegen.cpp`
Purpose: C++ OpenMP atomic codegen test focused on atomic `read`, `write`, `update`, and `capture` inside `#pragma omp parallel`, with emphasis on exception-sensitive evaluation, temporaries, destructors, and debug locations.

Important symbols/configuration:
- `// RUN:` lines exercise C++ default, `-std=c++98`, `-std=c++11`, and debug-info mode, plus `-fopenmp-simd` negative-runtime coverage.
- Globals `a` and `b` are the shared atomic scalars under test.
- `struct St` has ctor/dtor and `get()` returning `int&`; it forces temporary lifetime and cleanup handling around atomic regions.
- `parallel_atomic_ewc()` checks:
  - atomic read/write through `St().get()`
  - atomic update/capture for `%=` lowered as CAS loops
  - destructor emission differences (`invoke` vs `call`) across language modes
  - acceptance of `hint(6)` on `s.field++`
- `foo()` calls an external `mayThrow()` and returns `a`; `parallel_atomic()` verifies EH-aware atomic lowering and `!dbg` placement for read/write/update/capture.

Dependencies/integration role:
- Depends on Clang C++ codegen, EH lowering, debug metadata emission, OpenMP atomic lowering, and FileCheck.
- Acts as a regression test where semantic side effects around atomics matter as much as the atomic operation itself.
- Confirms SIMD-only mode remains runtime-free (`__kmpc`/`__tgt` absent).

Risks:
- Fragile against changes in temporary materialization, destructor cleanup strategy, and IR EH structure.
- Debug-location checks are line-sensitive and can break from unrelated source edits.
- `hint(6)` is present but only lightly validated here; most assertions target surrounding atomic forms rather than hint-specific lowering.

Study notes:
- The core theme is “evaluate expression correctly, then perform atomic access/update safely,” not just atomic opcode selection.
- `%=` update/capture is a good example of Clang choosing a `cmpxchg` retry loop because there is no matching `atomicrmw`.
- The `TERM_DEBUG` checks show that exception edges terminate via `__clang_call_terminate` while atomic instructions still carry source locations.
