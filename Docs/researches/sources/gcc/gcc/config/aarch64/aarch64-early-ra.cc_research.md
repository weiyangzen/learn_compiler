# Research: sources/gcc/gcc/config/aarch64/aarch64-early-ra.cc

## Purpose
This file implements an AArch64 RTL pass named `early_ra` that tries to assign FP/SIMD hard registers before the normal register allocator runs. The pass is deliberately narrow: it targets spill-free allocation for vector/FPR-heavy regions and can exploit strided multi-register SME2 accesses that are harder to recover later.

## Important APIs/Data Structures
The core type is the `early_ra` class. Key internal structures are `pseudo_reg_info`, `reg_copy_info`, `allocno_group_info`, `allocno_info`, `allocno_subgroup`, `allocno_copy_info`, `chain_candidate_info`, and `color_info`. Important public-facing entry points are `early_ra::execute()`, `pass_early_ra::gate()`, `pass_early_ra::execute()`, and `make_pass_aarch64_early_ra()`. The pass relies on RTL/DF infrastructure, recognizer data, instruction attributes such as `get_attr_stride_type`, and ABI clobber information.

## Control Flow
Execution starts in `early_ra::execute()`: `df_analyze()`, `preprocess_insns()`, `propagate_pseudo_reg_info()`, `choose_fpr_pseudos()`, and `process_blocks()`. Preprocessing classifies pseudo usage, register-class needs, copy relations, and stride candidates. Region processing walks CFG blocks backward, builds allocnos and hard-register live ranges, tracks calls and artificial refs, and may split isolated regions when profitable. `process_region()` then runs the allocator pipeline: `find_strided_accesses()`, `form_chains()`, `process_copies()`, `allocate_colors()`, optional `broaden_colors()`, `finalize_allocation()`, and `apply_allocation()`. Rewriting may replace pseudos with hard FPRs, insert moves to satisfy constraints, drop dead clobbers/insns, and convert consecutive SME2 accesses into strided forms.

## Dependencies
The file depends on a large slice of GCC backend infrastructure: RTL, DF, `rtl-ssa`, target hooks, instruction recognition, scheduling-sensitive attributes, reload helpers, and AArch64-specific generators such as `gen_aarch64_strided2`/`gen_aarch64_strided4`. It also depends on target feature globals like `TARGET_SIMD`, `TARGET_SVE`, and `TARGET_STREAMING_SME2`.

## Integration Points
This pass integrates into GCC’s RTL pass pipeline via `make_pass_aarch64_early_ra()`. It consumes liveness from DF, mutates insn patterns and notes, rescans changed insns with DF, and intentionally leaves anything complex or spill-prone to the normal register allocator. Its decisions directly affect later scheduling and final RA behavior.

## Risks
This is a high-risk file because it changes allocation before the main allocator and rewrites live RTL. Failure modes include invalid constraint repair, stale DF state after pattern mutation, wrong handling of partial ABI clobbers, and subtle lifetime mistakes when sharing hard registers across pseudo chains. The strided-access conversion path is especially sensitive because it rebuilds patterns and fixes an apparent generator-sharing issue manually.

## Test/Build Signals
The strongest signals are target RTL regression suites covering SIMD/SVE/SME2 code generation, DF verification (`df_verify()` is called), and dump-based inspection with `-fdump-rtl-*` plus `TDF_DETAILS`. Build success alone is weak; this pass needs execution tests that stress copies, calls, commutative constraints, isolated-region splitting, and strided LD1/ST1 formation.
