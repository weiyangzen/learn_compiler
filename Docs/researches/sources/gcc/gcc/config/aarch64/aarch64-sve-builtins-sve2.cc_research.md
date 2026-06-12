# Research: sources/gcc/gcc/config/aarch64/aarch64-sve-builtins-sve2.cc

## Purpose
This file implements the backend behavior for SVE2 ACLE intrinsics and registers them with the AArch64 SVE builtin framework. It covers a wide span of functionality: arithmetic, complex-dot and complex-rounding operations, fp8 conversions, tuple and full-width memory accesses, gather/scatter non-temporal forms, predicate moves, permutation helpers, saturation/rounding transforms, and mixed SVE/SME2 floating min/max behavior.

## Important APIs/Data Structures
- Helper selectors:
  - `unspec_cdot` maps rotation amounts to `UNSPEC_CDOT*`.
  - `unspec_sqrdcmlah` maps rotation amounts to `UNSPEC_SQRDCMLAH*`.
- Base helper classes:
  - `ld1uxq_st1xq_base` abstracts contiguous q-form memory accesses and exposes memory scalar/vector modes.
  - `ld234q_st234q_base` extends `full_width_access` for ld/st2q-4q operations.
- Representative specialized implementations:
  - algebraic/transform forms: `svaba_impl`, `svxar_impl`, `svclamp_impl`, `svcvtl_impl`, `svcvt_fp8_impl`, `svcvtn_impl`, `svcvtxnt_impl`;
  - permutation and lane forms: `svdup_laneq_impl`, `svextq_impl`, `svpext_lane_impl`, `svpsel_lane_impl`, `svuzpq_impl`, `svzipq_impl`, `svluti_lane_impl`;
  - memory forms: `svld1q_gather_impl`, `svld1uxq_impl`, `svld234q_impl`, `svldnt1_gather_impl`, `svldnt1_gather_extend_impl`, `svst1q_scatter_impl`, `svst1xq_impl`, `svst234q_impl`, `svstnt1_scatter_impl`, `svstnt1_scatter_truncate_impl`;
  - predicate and saturating families: `svmatch_svnmatch_impl`, `svpmov_impl`, `svpmov_lane_impl`, `svqcadd_impl`, `svqrdcmlah_impl`, `svqrdcmlah_lane_impl`, `svqrshl_impl`, `svqshl_impl`, `svrshl_impl`, `svsqadd_impl`, `svuqadd_impl`, `svsra_impl`;
  - `faminmaximpl`, which is explicitly shared between SVE and SME2-style vector modes.
- The large trailing `FUNCTION(...)` block is the exported registration table. It binds intrinsic names to reusable implementation classes and passes unspecs, fixed instruction codes, or mode constants as constructor parameters.

## Control Flow
The dominant runtime path is `expand(function_expander &e)`. Most implementations inspect predicate, tuple width, element signedness, group shape, or immediate arguments and then choose one exact `insn_code`, unspec family, or helper path. Some implementations rewrite arguments before expansion, such as converting right-rotate to left-rotate in `svxar_impl`, popping rotation immediates in `svcdot_impl` and `svqrdcmlah_impl`, or inserting an all-true predicate in `svldnt1_gather_extend_impl`.

Several classes also provide front-end simplification through `fold(gimple_folder &f)`. Examples include:
- `svaba_impl`, which redirects zero-add-absolute forms to `svabd` with a synthesized predicate;
- `svextq_impl`, which constructs a `vec_perm_builder` permutation for constant folding;
- `svmatch_svnmatch_impl`, which folds away `pfalse` cases;
- `svqrshl_impl`, `svqshl_impl`, and `svrshl_impl`, which rewrite constant-shift cases to simpler immediate-form intrinsics when saturation or rounding semantics allow it.

## Dependencies
- GCC middle-end/backend interfaces: `tree`, `gimple`, `rtl`, `tree-vector-builder.h`, `rtx-vector-builder.h`, `vec-perm-indices.h`, `recog.h`, `emit-rtl.h`, `explow.h`.
- Shared builtin framework headers: `aarch64-sve-builtins.h`, `aarch64-sve-builtins-base.h`, `aarch64-sve-builtins-functions.h`, and shape declarations.
- SVE2-specific declarations from `aarch64-sve-builtins-sve2.h`.
- AArch64 pattern-selection helpers such as `code_for_aarch64_sve*`, `code_for_aarch64_lane`, `code_for_aarch64_gather_*`, and many `UNSPEC_*` enumerators.

## Integration Points
- The file is the SVE2 implementation-side peer of the broader definition/shape machinery: shape objects decide signatures and overloads, then these classes provide exact lowering behavior.
- `faminmaximpl` is an explicit cross-boundary integration point: it handles ordinary SVE predicated/unpredicated forms and SME2 tuple-vector forms in one implementation based on group width.
- The registration block exposes many symbols under `aarch64_sve::functions`, letting the rest of the builtin framework reuse one implementation across many type and mode variants.

## Risks
- Many implementations encode semantic rewrites rather than direct lowering. Examples include rotation remapping, fold-time intrinsic redirection, and constant-shift canonicalization. These are efficient but vulnerable to off-by-one and semantic-equivalence mistakes.
- Full-width tuple memory operations and gather/scatter helpers depend on careful coordination between result mode, memory vector mode, and address-preparation helpers; a mismatch can quietly produce wrong code.
- The file mixes plain SVE2 and SME2-aware behavior. `faminmaximpl` shows how easy it is for one implementation to depend on both predicate state and tuple width, increasing the chance of feature-gating errors.
- The registration table is very large. Missing or mis-parameterized `FUNCTION(...)` entries are a practical maintenance risk, especially for fp8 and lane-specific families.

## Test/Build Signals
- The number of direct `use_exact_insn`, `map_to_unspecs`, and fixed `CODE_FOR_*` bindings makes backend pattern availability a strong build signal.
- The presence of many `fold(...)` methods means compile-time optimization tests are as important as code-generation tests; failures can appear as missed folds, wrong intrinsic rewrites, or RTL mismatches.
- No local tests exist here. Confidence comes from broad SVE2 ACLE coverage, especially for constant-foldable shift/permutation cases, full-width tuple loads/stores, gather/scatter operations, and fp8/complex-rotation intrinsics.
