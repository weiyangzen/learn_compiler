# Research: sources/gcc/gcc/omp-oacc-kernels-decompose.cc

## Purpose
This pass rewrites OpenACC `kernels` regions into a more explicit sequence of OpenACC compute constructs immediately before generic OpenMP lowering. Its goal is to convert a broad `kernels` region into a surrounding data region plus per-part compute regions that are either loop-oriented kernels or forced `gang-single` regions, while preserving enough clause information for later offloading passes.

## Important APIs/Data Structures
- `top_level_omp_for_in_stmt`: recognizes a top-level `GIMPLE_OMP_FOR` even when wrapped in frontend-generated `GIMPLE_BIND` or `GIMPLE_TRY` scaffolding.
- `adjust_region_code_walk_stmt_fn` and `adjust_region_code`: inspect statements to decide whether a region fragment can become `GF_OMP_TARGET_KIND_OACC_PARALLEL_KERNELS_GANG_SINGLE` or must remain `GF_OMP_TARGET_KIND_OACC_KERNELS` for later parloops-style analysis.
- `make_loops_gang_single`: walks nested loops in a sequentialized region, warns on illegal `gang` clauses, and strips them.
- `make_region_seq`: constructs a synthesized compute region around an arbitrary statement sequence and forces `num_gangs (1)` when the fragment must execute as `gang-single`.
- `transform_kernels_loop_clauses`: converts loop-local `gang/worker/vector` numeric clauses into enclosing region-level `num_gangs/num_workers/vector_length` clauses, and inserts explicit `auto` clauses when required.
- `omp_oacc_kernels_decompose_1`: main per-region transformation entry point; wraps the transformed body in a `GF_OMP_TARGET_KIND_OACC_DATA_KERNELS` region and a cleanup `try/finally`.
- `pass_omp_oacc_kernels_decompose`: GIMPLE pass registered under `"omp_oacc_kernels_decompose"`, gated by `flag_openacc` and `param_openacc_kernels == OPENACC_KERNELS_DECOMPOSE`.

## Control Flow
- The pass runs on the current function body via `walk_gimple_seq_mod`.
- `omp_oacc_kernels_decompose_callback_stmt` finds each `GIMPLE_OMP_TARGET` whose kind is `GF_OMP_TARGET_KIND_OACC_KERNELS`.
- `omp_oacc_kernels_decompose_1` splits original clauses into outer data clauses and inner compute-region clauses.
- The body is decomposed into top-level fragments:
  - top-level OpenACC loops become their own compute constructs;
  - non-loop top-level code becomes a synthesized `gang-single` region;
  - fragments with control flow or implicit/explicit `auto` loops can remain kernel-style regions for later parallel loop analysis.
- Clause rewriting propagates region-wide `num_gangs`, `num_workers`, and `vector_length` constraints, while moving compatible loop-local numeric arguments outward.
- The original `kernels` node is replaced in-place with a new OpenACC data region whose body is a transformed `try/finally`.

## Dependencies
- Uses core GCC GIMPLE/tree facilities: `gimple`, `gimple-iterator`, `gimple-walk`, `gimplify`, `fold-const`, and `tree-pass`.
- Depends on OpenMP/OpenACC common helpers from `gomp-constants.h` and `omp-general.h`.
- Uses diagnostics via `diagnostic-core.h` for warnings, `error_at`, `inform`, `sorry`, and `internal_error`.
- Relies on target region kind constants such as `GF_OMP_TARGET_KIND_OACC_KERNELS`, `GF_OMP_TARGET_KIND_OACC_DATA_KERNELS`, and `GF_OMP_TARGET_KIND_OACC_PARALLEL_KERNELS_GANG_SINGLE`.

## Integration Points
- Scheduled immediately before generic `lower_omp`, as stated in the file header.
- Produces GIMPLE forms consumed later by device-lowering and offloading passes rather than directly generating target code.
- Rewrites mapping clauses so outer data regions own most mappings while inner compute constructs see `present`-style semantics.
- Interacts with OMP lowering correctness through `OMP_CLAUSE_MAP_DECL_MAKE_ADDRESSABLE`, explicitly requesting later lowering to make certain declarations addressable.

## Risks
- The file documents a known conceptual gap around OpenACC `device_type` handling; much clause interpretation is currently valid only because GCC does not yet fully support `device_type` here.
- Region classification is conservative. Any control-flow-heavy fragment is forwarded as a kernels/parloops region because this pass cannot safely infer parallelization.
- Nested loop numeric clauses can conflict; the pass diagnoses incompatible worker/vector/gang counts but still has to mutate clause structure carefully.
- The `gang-single` fallback trades performance for legality, and the code contains `sorry`/`internal_error` paths around unsupported or bug-triggering situations such as PR100400-related cases.
- Mapping-clause rewriting is fragile for special map kinds, especially pointer-related ones that the pass intentionally refuses to duplicate because later passes ICE otherwise.

## Test/Build Signals
- Pass registration signals:
  - required property: `PROP_gimple_any`
  - finish flags: none
  - gate: OpenACC enabled and kernels decomposition mode selected
- Runtime diagnostics and dumps provide verification clues:
  - `dump_printf_loc` notes for `gang-single` and `parloops` parts
  - warnings for ignored `gang` clauses in conditionally executed loops
  - `error_at`/`inform` for conflicting or illegal numeric clauses
- Structural safety signals include `gcc_checking_assert`, `gcc_unreachable`, and `verify_gimple`-motivated unsharing comments.
- There are no standalone tests in the file; validation happens through GCC OpenACC compilation paths that exercise transformed `kernels` regions.
