# Research: sources/gcc/gcc/ipa-predicate.h

## Purpose
This header defines the compact representation GCC uses for interprocedural predicates and the condition records those predicates refer to. The abstraction lets IPA passes describe context-dependent facts about parameters and aggregate contents, then evaluate or remap those facts after cloning and inlining.

## Important APIs/data structures
- `struct expr_eval_op` and `typedef expr_eval_ops`: encode a symbolic unary/binary/ternary operation sequence applied to a parameter before a condition is tested. Each operation stores result type, constant operands, which operand position contains the parameter, and the `tree_code`.
- `struct condition`: the interned atomic fact a predicate can reference. It records parameter number, comparison code, comparison value, aggregate/by-reference addressing metadata, and the `expr_eval_ops` chain applied before the test.
- `struct inline_param_summary`: per-call-site probability hints used by predicate probability estimation. It tracks `change_prob` plus pointer-related flags for local/readonly memory and possible SRA candidacy.
- `class ipa_predicate`: fixed-size logical formula using `clause_t` bitmasks. Important API points are `predicate_testing_cond`, `not_inlined`, `operator&=`, `or_with`, `evaluate`, `probability`, `dump`, `debug`, `remap_after_duplication`, `remap_after_inlining`, `stream_in`, and `stream_out`.
- Special condition encodings in `ipa_predicate`: `false_condition`, `not_inlined_condition`, `first_dynamic_condition`, and sentinel `tree_code` values `is_not_constant`, `changed`, and `not_sra_candidate`.
- Free helpers: `dump_condition` and `add_condition`.

## Control flow
The header describes a two-level logical model. Individual `condition` objects are interned in a summary vector, and predicates then refer to them by bit position inside clause bitmaps. A predicate stores an array of clauses terminated by zero. Each clause is a set of alternative conditions, and the predicate is satisfied only when every clause has at least one satisfiable condition. Consumers therefore build predicates by creating/reusing conditions with `add_condition`, combining them with `operator&=` and `or_with`, and later evaluating or remapping them during inline-summary use.

`inline_param_summary` supports a separate probabilistic control flow: when predicates survive to inlining or cloning decisions, `probability` estimates how often their guarded code will need recomputation based on parameter stability.

## Dependencies
- Core GCC IR types: `tree`, `tree_code`, `HOST_WIDE_INT`.
- GCC GC-aware vectors: `vec<..., va_gc>`.
- IPA summary forward declarations such as `ipa_fn_summary`, `ipa_node_params`, and `agg_position_info`.
- LTO streaming types `lto_input_block` and `output_block`.
- Probability constants like `REG_BR_PROB_BASE`.

## Integration points
- `ipa_fn_summary` owns the backing `conditions` vector that `ipa_predicate` bit positions reference.
- IPA constant propagation, function summary, and inline-analysis code use these structures to express guards around specialized facts.
- LTO summary streaming relies on the declared `stream_in`/`stream_out` methods.
- `add_condition` also cooperates with node parameter summaries by marking parameters as predicate-relevant.

## Risks
- `clause_t` is 32-bit, so the total addressable condition space per predicate is capped at 32, including fixed sentinel conditions.
- `max_clauses` is only 8. Any consumer that tries to encode very complex context logic must accept conservative loss of precision.
- Sentinel `tree_code` reuse (`ERROR_MARK`, `IDENTIFIER_NODE`, `TREE_LIST`) is compact but non-obvious; misuse by new callers would create hard-to-debug semantic collisions.
- The representation assumes predicates can safely lose precision in the positive direction. Passes that accidentally require exactness would be unsound.

## Test/build signals
- The header’s primary signal is that dependent IPA summary and inlining code compiles against it.
- Runtime confidence should come from tests that create many distinct conditions, exercise aggregate/by-reference predicates, and verify predicate behavior survives inlining/LTO remapping.
- Since the header defines the semantic contract for `ipa-predicate.cc`, changes here should be accompanied by dump-based or summary-serialization tests rather than header-only compilation checks.
