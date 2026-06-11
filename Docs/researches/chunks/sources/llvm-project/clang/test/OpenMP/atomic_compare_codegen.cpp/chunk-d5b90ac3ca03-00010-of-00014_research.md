## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

This chunk is a partial `FileCheck` expectation block for Clang OpenMP `atomic compare` code generation. The visible checks are all under the `SIMD-ONLY0` prefix and validate exact LLVM IR control flow for compare/update/capture-style atomic compare lowering in a SIMD-only configuration.

Important visible symbols are FileCheck captures for local storage pointers: signed 32-bit `[[IX]]`, `[[IE]]`, `[[ID]]`, `[[IV]]`, `[[IR]]`; unsigned 32-bit `[[UIX]]`, `[[UIE]]`, `[[UID]]`, `[[UIV]]`, `[[UIR]]`; signed 64-bit `[[LX]]`, `[[LE]]`, `[[LD]]`, `[[LV]]`, `[[LR]]`; and unsigned 64-bit `[[ULX]]`, `[[ULE]]`, `[[ULD]]`, `[[ULV]]`, `[[ULR]]`. The expected IR repeatedly checks `load`, `store`, `icmp`, and branch patterns for compare forms.

The dependency here is LLVM’s test infrastructure: Clang emits LLVM IR, and `FileCheck` matches it using `// SIMD-ONLY0:` and `// SIMD-ONLY0-NEXT:` directives. The chunk depends on stable IR spelling, label sequencing, alignment, and SSA temporary structure.

The integration role is regression coverage for OpenMP atomic compare lowering. It verifies signed integer comparisons use `icmp sgt` / `icmp slt`, unsigned integer comparisons use `icmp ugt` / `icmp ult`, and equality uses `icmp eq`. It also checks capture behavior: old/current values are stored into `IV`, `UIV`, `LV`, or `ULV`, while successful equality comparisons store update values from `ID`, `UID`, `LD`, or `ULD` back into the target.

ABI/codegen-relevant details include `i32` accesses with `align 4`, `i64` accesses with `align 8`, and boolean result materialization. For 32-bit result variables the comparison result is `zext i1` to `i32`; for 64-bit result variables it is `zext i1` to `i32` followed by `sext i32` to `i64` before storing to `LR` or `ULR`.

Risks are mainly brittleness: this chunk checks exact block labels, temporary numbering, and instruction adjacency, so unrelated IR cleanup or control-flow restructuring can break the test even if semantics remain correct. The visible SIMD-only lowering uses explicit load/compare/branch/store sequences; no `cmpxchg` or `atomicrmw` is visible in this chunk.

Study notes: read the block as repeated template expansions over type and operator combinations. The key things to preserve are signed vs unsigned predicate choice, capture-store placement, result boolean widening, and the distinction between compare-only success paths and `else` capture paths.
