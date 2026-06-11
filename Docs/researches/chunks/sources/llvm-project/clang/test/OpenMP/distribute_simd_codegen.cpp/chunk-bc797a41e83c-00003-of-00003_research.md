## `sources/llvm-project/clang/test/OpenMP/distribute_simd_codegen.cpp`

Partial chunk of a Clang OpenMP codegen test. The visible content is almost entirely `FileCheck` expectations for LLVM IR emitted from OpenMP `target teams distribute simd`-style constructs, including device offloading entry wrappers and outlined team functions.

Purpose: verify exact IR lowering for OpenMP distribute/simd loops across different target/check prefixes, notably `CHECK21` and `CHECK23`, which appear to differ in pointer size/alignment expectations. The checks validate offloading wrapper functions, `__kmpc_fork_teams` calls, static loop scheduling setup, loop bound clamping, dispatch loops, SIMD metadata, and final-loop-variable updates.

Important symbols and patterns:
- Offload entry functions named like `__omp_offloading_...__Z23without_schedule_clausePfS_S_S__l70`, `__Z18static_not_chunkedPfS_S_S__l86`, `__Z14static_chunkedPfS_S_S__l103`, `__Z12test_precondv_l115`, and template case `__Z9ftemplateIiET_v_l135`.
- Outlined team functions use `.omp_outlined` suffix and receive `DOTGLOBAL_TID_`, `DOTBOUND_TID_`, plus captured arguments.
- Runtime calls:
  - `@__kmpc_fork_teams`
  - `@__kmpc_for_static_init_4`
  - `@__kmpc_for_static_init_4u`
  - `@__kmpc_for_static_fini`
- Loop state allocas: `.omp.iv`, `.omp.lb`, `.omp.ub`, `.omp.stride`, `.omp.is_last`.
- Scheduling constants are checked directly, e.g. `i32 91`, `i32 92`, chunk values like `i32 1`, `i32 5`, and bounds such as `4571423`, `16908288`, `99`.
- SIMD/codegen metadata is explicitly checked through `!llvm.access.group`, `!llvm.loop`, `!nontemporal`, `!nonnull`, and `!align`.

Dependencies and integration role: this test couples Clang OpenMP lowering to LLVM IR shape and the OpenMP runtime ABI. It verifies that generated device code calls the expected `libomp`/OpenMP runtime entry points with correct scheduling arguments and that target context unpacking uses the expected layout and pointer alignment for the checked target mode.

Risks:
- Highly brittle IR checks: naming, block layout, metadata numbering, alignment, or scheduling-code changes can require updates even if semantics remain correct.
- ABI-sensitive context unpacking is checked with raw `getelementptr` offsets and alignments, so target data layout changes can affect this file.
- Signed vs unsigned loop lowering is important: `static_chunked` uses `__kmpc_for_static_init_4u`, unsigned comparisons, and `nuw` GEPs, while other cases use signed comparisons.
- Metadata expectations matter for vectorization/non-temporal behavior; missing `!llvm.access.group` or `!nontemporal` would indicate a real lowering regression.

Study notes: read this as an executable specification for OpenMP distribute SIMD lowering. The main recurring flow is wrapper unpacks captures, calls `__kmpc_fork_teams`, outlined function initializes OpenMP static scheduling state, clamps upper bounds, runs an inner loop, finalizes with `__kmpc_for_static_fini`, then handles `.omp.final.then` updates for the logical loop variable.
