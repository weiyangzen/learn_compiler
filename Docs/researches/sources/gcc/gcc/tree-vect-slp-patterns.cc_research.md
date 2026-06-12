# Research: sources/gcc/gcc/tree-vect-slp-patterns.cc

## Purpose

`tree-vect-slp-patterns.cc` implements SLP-specific pattern recognition and rewrite support for GCC's tree vectorizer. Its job is to inspect already-built SLP trees, detect higher-level arithmetic idioms that span multiple sibling statements, and replace those trees with internal-function based pattern nodes that downstream vectorization can lower more efficiently. The file focuses on patterns that are awkward for the regular vectorizer pattern matcher because they may combine statements that are not related through a simple scalar dominator chain.

The file currently handles two broad families:

- Complex-number style idioms, including rotated complex add, complex multiply, complex fused multiply-add, and complex fused multiply-subtract variants.
- Alternating add/sub and FMA-based addsub blends that can be lowered to `IFN_VEC_ADDSUB`, `IFN_VEC_FMADDSUB`, or `IFN_VEC_FMSUBADD`.

## Important APIs And Data Structures

`vect_pattern_validate_optab(internal_fn, slp_tree)` is the central legality gate. It validates that a candidate internal function is defined, that the SLP node has a vector type, and that `direct_internal_fn_supported_p` says the target can implement the operation for that mode. It also emits vectorizer dump messages when diagnostics are enabled.

`vect_pattern` from `tree-vectorizer.h` is the abstract contract this file implements. Each matcher receives cached permutation and compatibility state plus a root `slp_tree *`, and each successful matcher later rewrites the tree through `build(vec_info *)`.

`slp_tree` is the core graph node manipulated throughout the file. The implementation depends heavily on:

- `SLP_TREE_CHILDREN`
- `SLP_TREE_REPRESENTATIVE`
- `SLP_TREE_VECTYPE`
- `SLP_TREE_LANE_PERMUTATION`
- `SLP_TREE_LOAD_PERMUTATION`
- `SLP_TREE_DEF_TYPE`
- `SLP_TREE_REF_COUNT`
- `SLP_TREE_CODE`

The file also relies on two caches passed through matcher entry points:

- `slp_tree_to_load_perm_map_t` memoizes whether a subtree's loads are linear and with what complex-lane layout.
- `slp_compat_nodes_map_t` memoizes whether two subtrees are structurally compatible for complex-operation matching.

Important helper routines include:

- `is_linear_load_p` and `linear_loads_p` for classifying subtree load layouts such as `PERM_EVENODD`, `PERM_ODDEVEN`, `PERM_EVENEVEN`, and `PERM_ODDODD`.
- `vect_match_expression_p` for recognizing either tree codes on assignments or combined function codes on calls.
- `vect_detect_pair_op` for recognizing paired plus/minus or multiply/multiply shapes across two SLP children.
- `compatible_complex_nodes_p` and `vect_validate_multiplication` for validating that multiply operands correspond to legal complex-number decompositions.
- `vect_build_swap_evenodd_node` and `vect_build_combine_node` for constructing new `VEC_PERM_EXPR` SLP nodes during rewrites.

Pattern classes defined here are:

- `complex_pattern`
- `complex_add_pattern`
- `complex_mul_pattern`
- `complex_fms_pattern`
- `complex_operations_pattern`
- `addsub_pattern`

## Control Flow

The file is organized as a matcher-and-rewrite pipeline.

First, helper code classifies subtree shapes. `linear_loads_p` walks a subtree recursively, caching results and reducing children with `vect_merge_perms`. Load nodes are recognized through `STMT_VINFO_DATA_REF`, while non-internal defs collapse to `PERM_TOP`, meaning the matcher cannot prove a stricter load layout but may still tolerate the subtree in some positions.

Second, expression-pair detection identifies candidate operations. `vect_detect_pair_op` checks whether two sibling expressions form `MINUS_PLUS`, `PLUS_MINUS`, `PLUS_PLUS`, or `MULT_MULT`, optionally enforcing an alternating even/odd blend layout on the parent permute. This is the shared front door for the complex-operation matchers.

Third, specialized matchers validate deeper semantics.

- `complex_add_pattern::matches` maps `MINUS_PLUS` to `IFN_COMPLEX_ADD_ROT90` and `PLUS_MINUS` to `IFN_COMPLEX_ADD_ROT270`, then requires the first operand subtree to be linear `PERM_EVENODD` and the second to be `PERM_ODDEVEN`.
- `complex_mul_pattern::matches` starts from a `MINUS_PLUS` pair, looks for multiply or multiply-add structure, optionally absorbs an FMA-like add when `-ffp-contract=fast` allows it, validates the complex operand layout, then chooses between `IFN_COMPLEX_MUL`, `IFN_COMPLEX_MUL_CONJ`, `IFN_COMPLEX_FMA`, and `IFN_COMPLEX_FMA_CONJ`.
- `complex_fms_pattern::matches` handles the subtractive fused form rooted at a scalar `MINUS_EXPR`, validates a nested `PLUS_MINUS` pair and a multiply subtree, then selects `IFN_COMPLEX_FMS` or `IFN_COMPLEX_FMS_CONJ`.
- `addsub_pattern::recognize` matches a permute of add/sub or FMA/FMS nodes with alternating lane sources and identical operand pairs, then chooses `IFN_VEC_ADDSUB`, `IFN_VEC_FMADDSUB`, or `IFN_VEC_FMSUBADD`.

Fourth, the matcher rewrites the SLP tree in place.

- `complex_pattern::build` is the common rewrite backend. For each node in its workset it creates a replacement `gimple` internal call, creates a fresh SSA name for the result, registers the call through `vec_info::add_pattern_stmt`, marks the new statement `pure_slp` and `vect_used_in_scope`, updates the representative statement, clears lane permutations, and leaves the original scalar statement reachable through pattern bookkeeping.
- `complex_add_pattern::build` rewires the root to use the first child directly and a synthesized even/odd swap node for the second child before delegating to `complex_pattern::build`.
- `complex_mul_pattern::build` and `complex_fms_pattern::build` free the old child subtrees, synthesize combined permute nodes where needed, reorder operands into the internal-function argument order, and then call the common builder.
- `addsub_pattern::build` handles its own rewrite logic directly, constructing the replacement internal call from representative operands and mutating the blend node in place.

Finally, the file exports its matcher table. `slp_patterns[]` registers `complex_operations_pattern` before `addsub_pattern`, and `num__slp_patterns` publishes the count. The comment explains the ordering choice: larger, more overlapping patterns are tried before smaller ones to reduce backtracking and premature matches.

## Dependencies

The file depends on GCC vectorizer, GIMPLE, and target-lowering infrastructure rather than standalone utilities.

Direct include dependencies that matter semantically include:

- `tree-vectorizer.h` for `vect_pattern`, `slp_tree`, `stmt_vec_info`, `vec_info`, and vectorizer bookkeeping macros.
- `internal-fn.h` for the internal function identifiers used as replacement operations.
- `gimple.h`, `gimple-fold.h`, and `gimple-iterator.h` for statement inspection and construction.
- `optabs-tree.h`, `insn-config.h`, `recog.h`, and `target.h` for target capability checks via `direct_internal_fn_supported_p`.
- `dbgcnt.h` and dump helpers for optional diagnostics.

Behaviorally, the code also depends on global compiler state:

- `flag_fp_contract_mode` controls whether floating-point multiply-add forms may be fused into complex FMA patterns.
- `OPTIMIZE_FOR_SPEED` is passed to target support checks.
- `vect_location` and `dump_enabled_p()` control debug output.

## Integration Points

This file plugs into the wider vectorizer through the `vect_pattern` interface declared in `tree-vectorizer.h`. The vectorizer's SLP pattern-recognition pass can iterate `slp_patterns[]`, invoke each recognizer with a root `slp_tree`, and call `build` on the first successful matcher.

The key outward-facing integration effects are:

- Creation of pattern statements through `vec_info::add_pattern_stmt`, which attaches the new internal call to vectorizer metadata while preserving its origin statement linkage through `vect_orig_stmt`.
- Mutation of `SLP_TREE_REPRESENTATIVE`, `SLP_TREE_CHILDREN`, `SLP_TREE_CODE`, and reference counts so later SLP analysis and code generation see the rewritten tree instead of the original scalar shape.
- Reliance on target hooks through `direct_internal_fn_supported_p`, which means pattern recognition is intentionally target-sensitive rather than purely structural.

This file does not itself emit final vector code. It prepares the SLP tree so later vectorizer stages can treat the matched idiom as a target-supported internal operation.

## Risks

The file performs invasive in-place rewrites on shared SLP tree nodes, so reference-count and ownership mistakes are a primary maintenance risk. Several paths increment `SLP_TREE_REF_COUNT`, free old nodes with `vect_free_slp_tree`, and replace representatives; any mismatch can lead to dangling structure, leaks, or inconsistent later analysis.

Pattern legality is sensitive to lane-layout inference. `linear_loads_p` collapses many cases to `PERM_UNKNOWN` or `PERM_TOP`, and some matchers accept `PERM_TOP` as a tolerated unknown. That is necessary for non-load inputs and invariants, but it increases the chance that a structurally similar but semantically different subtree slips through if compatibility checks are incomplete.

`compatible_complex_nodes_p` deliberately uses strict equivalence for many cases, including `same_data_refs` for loads and exact operand comparisons for externals. This reduces false positives but may reject profitable patterns involving adjacent struct elements or equivalent-but-not-identical trees, so pattern coverage is conservative.

Floating-point contraction policy is another sharp edge. Complex FMA formation is gated by `flag_fp_contract_mode == FP_CONTRACT_FAST` unless the vector type is non-floating. Any future change to contraction semantics must keep this file aligned with the rest of GCC's FP legality rules.

The file comments note explicit limitations:

- Replacements are currently limited to internal functions.
- Pattern application is one-way and not undone recursively.
- Entire SLP groups must match together; partial-group replacement is unsupported.

These constraints simplify implementation but make overlap ordering in `slp_patterns[]` significant. A newly added pattern can accidentally mask or preempt an existing one if matcher priority is not reviewed carefully.

## Test/Build Signals

The most concrete build signal in this file is target support validation through `vect_pattern_validate_optab`. A pattern only survives if the candidate internal function is directly supported for the node's vector type, so successful compilation and vectorization depend on backend optab coverage for the relevant `IFN_*` operation.

The file also emits vectorizer dump messages such as:

- discovery of an internal-function pattern in the SLP tree
- confirmation that the target supports the vectorized mode
- explanation that the target does not support the vector type or operation

Those dumps are strong runtime/debug signals when validating whether a pattern matched but was rejected for legality.

There are no self-contained tests in this translation unit. Practical validation for changes here would come from GCC vectorizer tests that exercise:

- rotated complex add recognition
- complex multiply, FMA, and FMS recognition with and without conjugation
- `-ffp-contract=fast` gating for floating-point fused forms
- add/sub blend lowering to `IFN_VEC_ADDSUB`, `IFN_VEC_FMADDSUB`, and `IFN_VEC_FMSUBADD`
- negative cases where unsupported targets, non-linear loads, or incompatible operand trees must avoid rewriting

From a build perspective, this file must remain consistent with declarations in `tree-vectorizer.h`, internal-function enumerations in `internal-fn.h`, and any backend support queried by `direct_internal_fn_supported_p`.
