# Research: sources/gcc/gcc/gimple-ssa-strength-reduction.cc

## Purpose

This file implements GCC's GIMPLE SSA straight-line strength reduction pass (`slsr`). Its role is to find repeated arithmetic and address-computation patterns along dominator paths that can be rewritten from multiplies or complex address expressions into cheaper adds, subtracts, copies, or rewritten `MEM_REF` forms. It explicitly complements IVOPTS rather than replacing loop induction-variable optimization: it targets leftover opportunities in scalar SSA form, including conditional cases where a useful basis is hidden behind PHI nodes.

The pass works on integer and pointer-oriented expressions. It recognizes candidate expressions in forms equivalent to `(B + i) * S`, `B + (i * S)`, and a specialized `CAND_REF` form for memory references whose address arithmetic can be redistributed to enable better RTL addressing. It then groups related candidates by base and stride, estimates profitability, inserts any needed initializers or PHI compensation code, rewrites profitable statements, and triggers simple dead-code elimination for now-unused feeding statements.

## Important APIs And Data Structures

### Candidate model

The central structure is `slsr_cand_d`, stored as `slsr_cand_t` in the global `cand_vec`. Each candidate records:

- `cand_stmt`: the defining GIMPLE statement.
- `base_expr`, `stride`, `index`: normalized representation of the expression.
- `cand_type`, `stride_type`: semantic typing needed to preserve legality across propagated casts and address rewrites.
- `kind`: one of `CAND_MULT`, `CAND_ADD`, `CAND_REF`, or `CAND_PHI`.
- `basis`, `dependent`, `sibling`: links forming a replacement tree rooted at basis-free candidates.
- `next_interp`, `first_interp`: alternate interpretations of the same statement.
- `def_phi`, `dead_savings`, `visited`, `cached_basis`: conditional-candidate bookkeeping.

`cand_idx` is a one-based index into `cand_vec`; element 0 is reserved as null.

### Candidate lookup and grouping

- `stmt_cand_map`: `hash_map<gimple *, slsr_cand_t>` from statements to their first candidate interpretation.
- `base_cand_map`: `hash_table<cand_chain_hasher>` mapping `base_expr` to candidate chains that can serve as potential bases.
- `cand_chain_d`: links candidates that share the same base expression.
- `alt_base_map` plus `name_expansions`: caches for reconstructing alternative affine bases when expensive optimization is enabled, mainly to improve `CAND_REF` matching.

### Increment profitability model

For unknown-stride trees, the pass reasons about distinct index differences using `incr_info_d`:

- `incr`: the increment value.
- `count`: number of uses in the candidate tree.
- `cost`: profitability score; `<= 0` means profitable.
- `initializer`: reusable SSA name for `stride * incr` if found or inserted.
- `init_bb`: block containing an existing initializer candidate.

Global controls include:

- `MAX_INCR_VEC_LEN = 16`: hard limit on tracked increments.
- `MAX_SPREAD = 16`: bound on PHI exploration breadth/depth.
- `param_max_slsr_candidate_scan`: param-based cap to avoid quadratic basis scans.
- `address_arithmetic_p`: changes sign-handling and rewrite strategy for pointer arithmetic.

### Core helper APIs

Important local routines:

- Candidate discovery: `slsr_process_phi`, `slsr_process_ref`, `slsr_process_mul`, `slsr_process_add`, `slsr_process_neg`, `slsr_process_cast`, `slsr_process_copy`.
- Basis discovery: `find_basis_for_candidate`, `find_basis_for_base_expr`, `record_potential_basis`, `find_phi_def`.
- Rewrite helpers: `replace_mult_candidate`, `replace_one_candidate`, `replace_refs`, `replace_ref`, `create_phi_basis`, `create_add_on_incoming_edge`, `introduce_cast_before_cand`.
- Profitability: `record_increments`, `analyze_increments`, `insert_initializers`, `phi_add_costs`, `phi_incr_cost`, `lowest_cost_path`, `total_savings`.
- Pass entry: `pass_strength_reduction::execute`.

Important GCC infrastructure APIs used throughout:

- CFG/dominance: `dom_walker`, `dominated_by_p`, `nearest_common_dominator`, `loop_optimizer_init`, `loop_optimizer_finalize`.
- GIMPLE editing: `gsi_for_stmt`, `gsi_replace`, `gsi_insert_before`, `gsi_insert_after`, `gsi_insert_on_edge`, `gsi_commit_edge_inserts`, `update_stmt`, `gimple_assign_set_rhs_with_ops`.
- SSA and PHI handling: `SSA_NAME_DEF_STMT`, `make_temp_ssa_name`, `create_phi_node`, `add_phi_arg`, `FOR_EACH_IMM_USE_STMT`.
- Cost modeling: `mult_by_coeff_cost`, `mul_cost`, `add_cost`, `neg_cost`, `convert_cost`.
- Address analysis: `get_inner_reference`, `valid_mem_ref_p`, `tree_to_aff_combination_expand`, `aff_combination_to_tree`.
- Cleanup/rewriting: `rewrite_to_defined_unconditional`, `simple_dce_from_worklist`.

## Control Flow

### 1. Pass setup and candidate discovery

`pass_strength_reduction::execute` initializes obstacks, candidate vectors/maps, and loop/dominator data via `loop_optimizer_init(AVOID_CFG_MODIFICATIONS)`. It then walks the CFG in dominator order using `find_candidates_dom_walker`.

`find_candidates_dom_walker::before_dom_children` processes each basic block in two phases:

- PHIs first via `slsr_process_phi`.
- Non-throwing statements next, looking for:
  - memory-reference rewrites (`slsr_process_ref`) on single-assignment memory accesses,
  - integer/pointer multiplies, adds/subtracts, negates, legal casts, and copies.

Each processor normalizes the observed statement into one or more candidate interpretations and stores them through `alloc_cand_and_find_basis`. That function:

- allocates a candidate,
- assigns its vector index,
- computes hidden PHI metadata for multiplies,
- finds a basis candidate when possible,
- records the candidate in `base_cand_map`,
- optionally records an alternative affine base for `CAND_REF`.

### 2. Basis formation

`find_basis_for_candidate` first searches for a directly dominating candidate with equal kind, stride, compatible types, and matching base. If none is found:

- multiply candidates may look through `def_phi` for a hidden basis represented by a `CAND_PHI`,
- reference candidates may try an alternative affine base when expensive optimizations are enabled.

If a basis is found, the pass links the candidate into the basis tree through `dependent` and `sibling`.

### 3. Candidate-tree analysis

`analyze_candidates_and_replace` scans `cand_vec` for roots: candidates with `basis == 0` and at least one dependent. Each root defines a related candidate tree.

The tree is handled in three modes:

- `CAND_REF` root: `replace_refs` rewrites all related address candidates directly.
- Constant stride tree: `replace_uncond_cands_and_profitable_phis` rewrites unconditional candidates immediately and handles PHI-hidden candidates only when compensation-add costs are justified.
- SSA stride tree: the pass performs increment-based profitability analysis.

### 4. Increment analysis for SSA strides

For unknown strides, the pass:

- sets `address_arithmetic_p` for pointer-add candidate trees,
- counts surviving candidates,
- builds `incr_vec` via `record_increments`,
- evaluates each increment via `analyze_increments`,
- places reusable `stride * incr` initializers with `insert_initializers`,
- rewrites profitable candidates with `replace_profitable_candidates`.

The profitability model distinguishes speed from size:

- speed mode uses `lowest_cost_path`, favoring a profitable dependent path;
- size mode uses `total_savings`, summing the whole tree.

PHI-fed candidates add extra cost through `phi_incr_cost` or `phi_add_costs`, and may also contribute dead-code savings if feeding computations become removable.

### 5. Rewriting

Rewrites depend on candidate shape:

- `replace_mult_candidate` handles constant-stride multiply-style reductions.
- `replace_one_candidate` handles increment-driven rewrites for SSA strides.
- `replace_ref` / `replace_refs` rebuild `MEM_REF` plus `POINTER_PLUS_EXPR` address trees.
- `replace_conditional_candidate` creates compensation PHIs and incoming-edge adds before final replacement.

Conditional rewriting uses `create_phi_basis` / `create_phi_basis_1` to synthesize a new PHI basis mirroring the original control-flow merge, with edge-local adjustments created by `create_add_on_incoming_edge`.

### 6. Cleanup and teardown

After all trees are processed, `analyze_candidates_and_replace` commits deferred edge insertions using `gsi_commit_edge_inserts()` and runs `simple_dce_from_worklist` on recorded SSA uses. `execute` then tears down loop info, maps, vectors, caches, and obstacks.

## Dependencies

This file depends on several GCC middle-end subsystems:

- GIMPLE and SSA IR support from `gimple.h`, `gimple-iterator.h`, `ssa.h`, `tree-ssa-dce.h`, `gimple-fold.h`.
- CFG, loop, and dominator services from `cfghooks.h`, `cfgloop.h`, `tree-cfg.h`, `domwalk.h`.
- Tree/address analysis from `tree-ssa-address.h`, `tree-affine.h`, `stor-layout.h`, `fold-const.h`, `gimplify-me.h`.
- Target cost modeling from `expmed.h` and machine-mode data via `backend.h` / `rtl.h`.
- EH and statement safety filtering from `tree-eh.h` and `stmt_could_throw_p`.

Operationally, the pass assumes valid SSA form, CFG, and dominator information on entry. It also depends on later or adjacent cleanup machinery:

- `rewrite_to_defined_unconditional` for undefined-overflow-sensitive rewrites.
- `simple_dce_from_worklist` to clean up dead feeding computations after replacement.

## Integration Points

The pass is registered as a GIMPLE pass named `"slsr"` through `make_pass_strength_reduction` and `pass_strength_reduction`. Its `gate` is controlled by `flag_tree_slsr`, and its declared required properties are `PROP_cfg | PROP_ssa`.

It integrates with earlier optimization passes by consuming normalized SSA/GIMPLE produced upstream, especially copy/cast propagation and affine/address simplification. It integrates with later middle-end and RTL stages by:

- simplifying arithmetic into cheaper SSA operations,
- exposing dead code to SSA DCE,
- converting certain address forms into `MEM_REF` shapes that can produce better RTL addressing.

The file also integrates with GCC's dump infrastructure through `dump_candidate`, `dump_cand_vec`, `dump_cand_chains`, and `dump_incr_vec`, which are guarded by `dump_flags & TDF_DETAILS`.

## Risks

### Semantic and legality risks

- Cast movement is carefully restricted by `legal_cast_p_1`; incorrect relaxation would change wrapping/overflow semantics.
- Pointer arithmetic is treated specially via `address_arithmetic_p`; sign-folding and `-1` profitability rules differ, and mixing integer and pointer cases is error-prone.
- Conditional basis creation requires strict dominance and loop-hierarchy constraints. The code rejects cases where a hidden basis does not properly dominate the PHI or predecessor blocks.
- `replace_ref` must preserve alignment and reference metadata; mis-handling would degrade correctness or aliasing behavior.

### Analysis limitations and heuristics

- The file explicitly does not recognize some mathematically valid forms such as `(S * i) - B`.
- Candidate scans are capped by `param_max_slsr_candidate_scan`, which prevents pathological compile time but can miss opportunities.
- Only `MAX_INCR_VEC_LEN` increments and `MAX_SPREAD` PHI traversals are tracked; overflow of either bound suppresses optimization.
- Initializer placement is conservative: if one common legal placement is not available, the increment is abandoned instead of attempting multiple initializers.
- Profitability does not fully account for some cast-introduction costs, which the file notes as a limitation.

### Maintenance risks

- The pass relies on many global statics (`cand_vec`, maps, increment state, `address_arithmetic_p`), which makes reasoning about reentrancy and future refactoring harder.
- Multiple interpretations per statement (`next_interp` / `first_interp`) complicate rewrite bookkeeping; missing one interpretation would leave stale candidate metadata.
- Dead-savings estimates depend on recursive use tracing in `uses_consumed_by_stmt`, which is bounded at depth 10 and may be conservative.

## Test/Build Signals

Build and runtime signals visible in the file:

- The pass is compiled into GCC as a standard GIMPLE optimization pass and returns `0` from `execute`, signaling no special todo flags.
- It requires SSA and CFG properties, so any test exercising it must reach this pass with valid SSA form.
- Diagnostics are available through GCC dump output under the `slsr` pass name and `TDF_DETAILS`, including candidate vectors, chains, increment data, and replacement decisions.
- The implementation contains many `gcc_assert` and `gcc_unreachable` checks, indicating expected invariants around candidate lookup, increment handling, and rewrite cases.
- The pass invokes `simple_dce_from_worklist`, so tests should often validate not just replacement of the target statement but cleanup of now-dead feeding adds/casts/copies.
- Address-rewrite cases should be validated with codegen-sensitive tests, because the intended gain for `CAND_REF` is improved downstream RTL addressing rather than only visible GIMPLE simplification.

Useful test themes inferred from the implementation:

- constant-stride integer multiply chains with dominating bases,
- PHI-hidden bases across conditionals, including nested PHIs up to profitability limits,
- cast-propagated cases involving widening but not illegal narrowing/wrap changes,
- pointer-add/addressing cases that exercise `CAND_REF` restructuring and `valid_mem_ref_p`,
- cases where dead feeding statements should disappear after replacement,
- negative cases where dominance, loop level, pointer legality, or increment overflow must prevent transformation.
