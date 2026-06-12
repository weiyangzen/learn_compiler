# Research: sources/gcc/gcc/tree-ssa-ccp.cc

## Purpose
`tree-ssa-ccp.cc` implements SSA-based conditional constant propagation for GIMPLE, including bitwise/partial-constant propagation, branch executability discovery, constant substitution/folding, and a small post-IPA warning pass. The primary optimization pass is `ccp`, which computes a lattice value for each SSA name and then rewrites the function based on the fixed point.

## Important APIs and Data Structures
- Lattice enum `ccp_lattice_t`:
  - `UNINITIALIZED`
  - `UNDEFINED`
  - `CONSTANT`
  - `VARYING`
- `class ccp_prop_value_t`:
  - `lattice_val`
  - `value`
  - `mask`
  The `mask` enables partial-constant reasoning for integer/pointer values.
- Global lattice storage:
  - `static ccp_prop_value_t *const_val`
  - `static unsigned n_const_val`
- Propagation engine:
  - `class ccp_propagate : public ssa_propagation_engine`
  - overrides `visit_stmt` and `visit_phi`
- Rewrite/folding engine:
  - `class ccp_folder : public substitute_and_fold_engine`
  - overrides `value_of_expr` and `fold_stmt`
- Core lattice helpers:
  - `get_default_value`
  - `get_value`
  - `get_constant_value`
  - `set_value_varying`
  - `canonicalize_value`
  - `valid_lattice_transition`
  - `set_lattice_value`
  - `ccp_lattice_meet`
- Statement evaluation:
  - `likely_value`
  - `surely_varying_stmt_p`
  - `ccp_fold`
  - `evaluate_stmt`
  - `visit_assignment`
  - `visit_cond_stmt`
- Bitwise propagation helpers:
  - `get_value_for_expr`
  - `get_value_from_alignment`
  - `bit_value_unop`
  - `bit_value_binop`
  - `bit_value_mult_const`
  - `bit_value_assume_aligned`
- Pass orchestration:
  - `ccp_initialize`
  - `do_dbg_cnt`
  - `ccp_finalize`
  - `do_ssa_ccp`
  - `make_pass_ccp`
- Extra transformations folded during final rewrite:
  - `fold_builtin_alloca_with_align`
  - `insert_clobber_before_stack_restore`
  - `insert_clobbers_for_var`
- Post-IPA warning pass:
  - `pass_post_ipa_warn`
  - `make_pass_post_ipa_warn`

## Control Flow
The pass runs in three broad phases.

First, `ccp_initialize` allocates the lattice array and preclassifies statements. Statements that are obviously never constant are marked as not worth re-simulating, and any SSA defs they produce are forced to `VARYING`. PHIs remain active except virtual PHIs, which are ignored by this pass.

Second, `ccp_propagate.ssa_propagate()` drives the fixed-point simulation:
- `visit_phi` computes the meet across executable incoming edges only, allowing constants to survive dead edges.
- `visit_stmt` dispatches to:
  - `visit_assignment` for `GIMPLE_ASSIGN` and value-returning `GIMPLE_CALL`
  - `visit_cond_stmt` for `GIMPLE_COND` and `GIMPLE_SWITCH`
  - a fallback that marks other defs varying
- `evaluate_stmt` is the main semantic evaluator. It first asks `likely_value` whether the result is plausibly constant, undefined, or varying. It then attempts regular folding with `ccp_fold`, and if that is insufficient it falls back to bit-mask propagation for integers and pointers.

The bit-CCP path is substantial. It can derive alignment-based pointer constants, partially known results for arithmetic and bit operations, constrained outcomes for comparisons, modulo/division-by-power-of-two reasoning, and additional facts from builtins such as `malloc`, `alloca`, `assume_aligned`, `aligned_alloc`, `bswap`, and `bitreverse`. It also uses existing nonzero-bit facts and can propagate copies through the lattice when safe.

Third, `ccp_finalize` materializes the fixed point:
- applies debug-counter filtering
- records derived pointer alignment or integer bitmask facts back into SSA metadata
- runs `substitute_and_fold` through `ccp_folder`
- performs CCP-specific rewrite opportunities such as:
  - folding conditions to true/false
  - replacing pure/const calls whose result became constant
  - folding `alloca_with_align` into a fixed temporary array plus restore-point clobbers
  - dropping redundant `__builtin_assume_aligned`
  - forcing constant loads/calls into explicit RHS constants where generic propagation is not enough

`do_ssa_ccp` wraps the pass with dominator computation and cleanup. If rewriting changed the CFG, it returns `TODO_cleanup_cfg` and clears loop-closed SSA state.

The file also defines `pass_post_ipa_warn`, which is separate from CCP proper. That pass scans calls after IPA and emits `nonnull` / `nonnull_if_nonzero` diagnostics, optionally consulting the ranger for nonzero inference.

## Dependencies
- SSA propagation and folding infrastructure: `tree-ssa-propagate.h`, `gimple-fold.h`, `substitute_and_fold_engine`.
- GIMPLE/SSA core: `gimple.h`, `ssa.h`, `tree-cfg.h`, `gimple-iterator.h`, `tree-pass.h`.
- Constant/value helpers: `fold-const.h`, `wide-int`, `tree-vector-builder.h`, `stringpool.h`.
- IPA-derived facts: `ipa-cp.h`, `ipa-prop.h`, `cgraph.h`, `symbol-summary.h`.
- Range/warning infrastructure for the post-IPA pass: `gimple-range.h`, `diagnostic-core.h`.
- Builtin/internal call handling: `builtins.h`, `internal-fn.h`.
- Storage/layout/alignment utilities: `stor-layout.h`, `optabs-query.h`, `gimplify.h`.
- Public bit-value helper declarations are shared through `tree-ssa-ccp.h`.

## Integration Points
- `pass_ccp` is a standard `gimple_opt_pass` gated by `flag_tree_ccp`.
- The pass relies on dominators, executable-edge tracking in the SSA propagation engine, and later CFG cleanup.
- It feeds back facts into pointer info (`set_ptr_info_alignment`) and integer bitmasks (`set_bitmask`), so later passes can benefit from CCP-discovered alignment/nonzero information.
- It consumes IPA constant-propagation facts for parameter bit masks (`ipcp_get_parm_bits`) and supports `flag_ipa_bit_cp`.
- `ccp_folder` plugs into GCC's generic substitution/folding framework rather than open-coding all rewrites.
- The post-IPA warning pass integrates with `warn_nonnull`, built-in metadata, and the ranger.

## Risks
- Correctness depends on monotone lattice updates. The file defends this with `valid_lattice_transition` and by re-meeting values in `set_lattice_value`; changes here are high risk.
- Partial-constant propagation is deliberately conservative but still complex, especially for shifts, rotates, arithmetic overflow, NaNs, and pointer-alignment reasoning.
- Some optimizations are gated by statement resimulation rules (`prop_simulate_again_p`); using stale copy values would be unsound, and the code contains explicit checks to avoid that.
- `fold_builtin_alloca_with_align` rewrites stack allocation shape and injects clobbers around `STACK_RESTORE`; mistakes there can affect lifetime and aliasing semantics rather than just constant folding.
- The pass mixes compile-time heuristics and optimization facts, such as alloca size thresholds and expensive bit-enumeration caps, so behavior can vary significantly by optimization level and flags.

## Test/Build Signals
- The file is rich in `dump_file` detail logging, `DEBUG_FUNCTION` output (`debug_lattice_value`), assertions, and comments that reference historical regressions such as PR65851.
- `pass_data_ccp` requires `PROP_cfg | PROP_ssa` and finishes with `TODO_update_address_taken`, while `do_ssa_ccp` may request `TODO_cleanup_cfg`; those are concrete build/pipeline signals for pass scheduling.
- The separate `post_ipa_warn` pass indicates this file is not only about optimization but also about preserving diagnostics after IPA rewriting.
- Comments cite the original SSA-CCP literature and document cases where folding intentionally avoids aggressive assumptions, which is a sign the implementation is regression-tested against subtle undefinedness and executability cases.
