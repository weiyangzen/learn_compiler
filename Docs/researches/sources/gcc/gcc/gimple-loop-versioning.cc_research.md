# Research: sources/gcc/gcc/gimple-loop-versioning.cc

## Purpose
`gimple-loop-versioning.cc` implements a GIMPLE loop-versioning pass that specializes loops for the common case in which certain invariant stride values are equal to `1`. The optimized clone removes or simplifies address multiplications that block vectorization or obscure simple memory patterns, while the original loop remains as the fallback path when runtime checks fail.

## Important APIs and data structures
- `enum inner_likelihood`: classifies whether an inferred stride probably indexes an array's innermost dimension.
- `struct address_term_info`: records one additive term of an address expression, including its multiplier, inferred stride, innermost-dimension likelihood, and whether `stride == 1` is versionable.
- `class address_info`: groups one canonicalized address expression plus accessed offset range for later analysis.
- `struct address_info_hasher`: pools address fragments with identical base/term structure so offset ranges can be merged.
- `class loop_info`: per-loop state for cost modeling and scheduling, including `rejected_p`, `subloops_benefit_p`, `num_insns`, `outermost`, `block_list`, `unity_names`, and `optimized_loop`.
- `class loop_versioning`: the main pass engine. Key methods include `analyze_blocks`, `prune_conditions`, `make_versioning_decisions`, `version_loop`, and `run`.
- `loop_versioning::name_prop`: substitutes `1` for chosen SSA names inside the optimized clone and folds the resulting code.
- `pass_loop_versioning` / `make_pass_loop_versioning`: pass wrapper exposing the `"lversion"` GIMPLE pass.

## Control flow
The pass starts in `pass_loop_versioning::execute`, which requires more than one loop, enables GCC's ranger infrastructure, runs `loop_versioning (fn).run ()`, and disables ranger afterward. `run` has a strict four-stage pipeline: analyze candidate loops and addresses, prune impossible runtime conditions, apply the cost model and choose which loops to version, then implement those decisions.

`analyze_blocks` walks loops from innermost outward. It rejects the synthetic function-level loop, cold loops, loops beneath already-rejected subloops, and blocks containing statements deemed too expensive to duplicate. For innermost loops it scans all statement operands, feeding `analyze_expr`, which recognizes `ARRAY_REF` and `MEM_REF` addressing patterns and records address fragments through `record_address_fragment`.

`record_address_fragment` decomposes an SSA-based address into canonical additive terms, folds constant multipliers and offsets, optionally peels a symbolic pointer base, and interns the resulting `address_info` in a hash table. `analyze_address_fragment` then examines each term using a cheap multiplication pattern matcher first (`find_per_loop_multiplication`), then scalar-evolution analysis (`analyze_term_using_scevs`), and finally a fallback heuristic (`analyze_arbitrary_term`). The result is a set of candidate invariant SSA names for which `name == 1` would make accesses consecutive. `version_for_unity` records those names in the owning loop and tracks the outermost loop that could legally hoist all checks.

`prune_conditions` computes dominators and runs `lv_dom_walker`, which visits loop headers and uses ranger-backed `range_of_expr` queries to drop any scheduled `name == 1` checks that can never succeed. `make_versioning_decisions` then walks loops from inner to outer, accumulates instruction counts, merges profitable subloop conditions upward, enforces `param_loop_versioning_max_inner_insns` and `param_loop_versioning_max_outer_insns`, and either queues a loop directly or falls back to queueing profitable subloops.

`version_loop` builds a disjunction of `name != 1` checks selecting the original loop, forces it into GIMPLE form, and calls generic `loop_version` to create the optimized clone. On success it assigns hierarchical discriminators to distinguish profile data across versions, inserts any feeder statements for the condition, and later `implement_versioning_decisions` updates SSA before using `name_prop::substitute_and_fold` to rewrite the optimized clone under the assumption that the chosen names equal `1`.

## Dependencies
- Loop and scalar-evolution analysis: `cfgloop.h`, `tree-ssa-loop.h`, `tree-scalar-evolution.h`, `tree-ssa-loop-ivopts.h`.
- GIMPLE and CFG utilities: `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-pass.h`.
- Runtime simplification and folding: `fold-const.h`, `tree-ssa-propagate.h`, `tree-inline.h`.
- Range reasoning: `gimple-range.h`, plus explicit `enable_ranger` / `disable_ranger` use.
- OpenMP/vector heuristics: `tree-vectorizer.h`, `omp-general.h`, used mainly for estimating profitable scale limits.
- Versioning and SSA maintenance: `tree-into-ssa.h`, `loop_version`, and statement substitution machinery.
- Profile differentiation: `hierarchical_discriminator.h`.

## Integration points
- Uses GCC's generic loop-versioning helper `loop_version` rather than cloning CFG manually.
- Depends on `estimate_num_insns` and loop optimization flags to feed the cost model.
- Consumes scalar-evolution results and ranger range queries to refine legality and profitability.
- Writes optimization remarks through dump infrastructure, including missed-optimization messages when loops are too large or versioning fails.
- Post-processes the cloned loop with SSA update and local folding so later passes see a simplified stride-1 specialization.
- Exposes itself as pass `"lversion"` gated by `flag_version_loops_for_strides`, making it part of the normal GIMPLE loop optimization pipeline.

## Risks
- Address decomposition is heuristic. If canonicalization misses an important term or misidentifies the relevant stride, the pass can either miss useful opportunities or add unhelpful code growth.
- The innermost-dimension classifier intentionally guesses from limited evidence, especially for C pointer arithmetic and Fortran descriptor patterns. Poor guesses hurt profitability.
- Cost-model decisions depend on instruction estimates and separate inner/outer thresholds; small tuning shifts can change which level of a nest gets versioned.
- `name_prop` assumes substituted stride names are safe to rewrite to constant one inside the optimized clone; stale SSA or missed feeder statements would break this assumption.
- The pass duplicates loops and then annotates them with discriminators for AutoFDO. Incorrect placement or failure to preserve profile identity could distort feedback-driven optimization.

## Test/build signals
- `pass_data_loop_versioning` declares a `GIMPLE_PASS` named `"lversion"` with `PROP_cfg` required; tests must run in a loop-optimized CFG phase.
- `pass_loop_versioning::gate` checks `flag_version_loops_for_strides`, so tests need that optimization option enabled.
- The file asserts `scev_initialized_p ()` and explicitly enables ranger for the pass, signaling that both scalar-evolution and range-query infrastructure are required preconditions.
- User-facing dump paths exist for successful versioning, oversized loops, impossible conditions, and address-analysis notes, providing stable optimization-report signals.
- `implement_versioning_decisions` always performs `update_ssa (TODO_update_ssa)` after any successful cloning, so SSA verifier failures are a strong regression signal for this pass.
