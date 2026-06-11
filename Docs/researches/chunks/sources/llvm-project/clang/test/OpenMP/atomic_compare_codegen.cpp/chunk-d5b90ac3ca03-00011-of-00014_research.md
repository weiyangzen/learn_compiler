## `sources/llvm-project/clang/test/OpenMP/atomic_compare_codegen.cpp`

**Purpose:** This chunk is a large FileCheck expectation block for Clang OpenMP atomic compare code generation, specifically `SIMD-ONLY0` IR checks. It validates that OpenMP `atomic compare` forms are lowered into explicit load/compare/branch/store control flow under a SIMD-only configuration.

**Visible behavior:** The checked IR repeatedly exercises compare-and-update patterns across scalar types:

- Unsigned long-like values: `ULX`, `ULE`, `ULD`, `ULV`, `ULR`
- Signed long long-like values: `LLX`, `LLE`, `LLD`, `LLV`, `LLR`
- Unsigned long long-like values: `ULLX`, `ULLE`, `ULLD`, `ULLV`, `ULLR`
- Float values: `FX`, `FE`, `FD`, `FV`, plus integer result temp `IR`

The integer sections check `icmp` predicates:

- Unsigned comparisons: `ugt`, `ult`, `eq`
- Signed comparisons: `sgt`, `slt`, `eq`

The floating section checks ordered floating comparisons:

- `fcmp ogt`
- `fcmp olt`
- `fcmp oeq`

The expected lowering pattern is mostly:

1. Load current `x`.
2. Optionally store current `x` into capture variable `v`.
3. Compare `x` and expression value `e`.
4. Conditionally store either `e` or desired value `d` back to `x`.
5. In some forms, materialize comparison result into `r`/`IR`, then branch on that result.
6. In compare-fail capture forms, store original/current `x` into `v` in the `else` path.

**Important symbols/configuration:** `SIMD-ONLY0` is the FileCheck prefix driving this expected IR. `TMP####`, `CMP####`, `CONV####`, and block labels such as `if.then####` are FileCheck regex captures for compiler-generated SSA names and basic blocks. The pointer names like `[[LLX]]` and `[[FX]]` refer to earlier FileCheck captures outside this chunk.

**Dependencies:** This is LLVM lit/FileCheck-based test source. It depends on Clang’s OpenMP frontend/codegen producing stable enough IR structure for these checks. The visible code assumes LLVM opaque pointer syntax: `ptr`.

**Integration role:** The chunk is part of a regression test ensuring OpenMP atomic compare semantics are preserved during Clang code generation for many type/operator/capture combinations, including SIMD-only paths.

**Risks:** The test is extremely brittle to benign IR restructuring: different block numbering, optimization decisions, changed capture lowering, or altered comparison materialization could require mass updates. Because it checks long repeated IR sequences, a semantic regression may be hard to isolate by reading failures manually.

**Study notes:** Focus on predicate selection. Signed integers must use `sgt`/`slt`; unsigned integers must use `ugt`/`ult`; floats use ordered comparisons, so NaN behavior is intentionally not unordered. The repeated `zext i1 -> i32` and sometimes `sext i32 -> i64` sequences show result capture width following the destination result variable type.
