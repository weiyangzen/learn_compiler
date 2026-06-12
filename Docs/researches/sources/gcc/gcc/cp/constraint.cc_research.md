# Research: sources/gcc/gcc/cp/constraint.cc

## Purpose

`constraint.cc` is the GCC C++ frontend implementation for constraints, concepts, and requires-expressions. It owns three linked responsibilities: building constraint expressions during semantic analysis, normalizing those expressions into GCC's internal constraint forms, and evaluating or comparing them during template satisfaction, overload resolution, and diagnostics.

## Important APIs/Data Structures

`processing_constraint_expression_sentinel` and `processing_constraint_expression_p()` gate special parsing/substitution behavior while a constraint expression is being built, preventing concept-ids from being prematurely reduced to plain boolean values.

`subst_info`, `sat_info`, and `norm_info` carry context across substitution, satisfaction, and normalization. `sat_info` adds the distinction between ordinary error reporting and explicit "why unsatisfied" reporting. `norm_info` tracks the originating declaration, initial template parameters, and an optional diagnostic context chain that records where an atomic constraint came from.

Constraint normalization produces internal trees with codes such as `CONJ_CONSTR`, `DISJ_CONSTR`, and `ATOMIC_CONSTR`. Atomic constraints store the source expression plus a parameter mapping; helpers such as `atomic_constraints_identical_p`, `constraints_equivalent_p`, and `hash_atomic_constraint` treat these nodes as the canonical unit for equivalence and subsumption.

Several caches are central to performance and behavior:

- `norm_cache` memoizes normalized concept-ids.
- `atom_cache` interns atomic constraint nodes for cheap pointer-based comparison.
- `normalized_map` caches normalized constraints for declarations and expressions.
- `decl_satisfied_cache` and the `satisfaction_cache`/`sat_entry` machinery cache satisfaction results and also record whether a result may be unstable because of incomplete types or recursive evaluation.

Externally visible entry points include `set_constraints`, `get_trailing_function_requirements`, `build_concept_check`, `build_type_constraint`, `finish_requires_expr`, `constraints_satisfied_p`, `evaluate_concept_check`, `evaluate_requires_expr`, `equivalent_constraints`, `more_constrained`, `at_least_as_constrained`, and `diagnose_constraints`.

## Control Flow

The file starts by validating parser-built constraint expressions. `finish_constraint_or_expr`, `finish_constraint_and_expr`, and `finish_constraint_primary_expr` ensure operands are or can become `bool` and preserve source ranges. `combine_constraint_expressions` is the simple front-end combiner used when different sources of constraints must be conjoined.

Normalization is the first major phase. `get_normalized_constraints_from_decl` resolves the right declaration or most-general template, gathers the associated constraint information, and invokes `normalize_expression`. Logical `&&` and `||` are lowered to `CONJ_CONSTR` and `DISJ_CONSTR`; everything else becomes an atomic constraint unless it is a concept-id, which is recursively expanded by `normalize_concept_check` or `normalize_concept_definition`. During this walk, the file builds parameter mappings so later satisfaction can reconstruct the right argument vector for each atomic expression.

Satisfaction is the second major phase. `constraint_satisfaction_value` dispatches either to declaration constraints or non-declaration constraints such as concept-ids, nested requirements, placeholder `auto` constraints, and requires-expressions. Normalized trees are evaluated by `satisfy_constraint_r`, which recurses through conjunctions, disjunctions, and atoms. `satisfy_atom` does the real work: instantiate the parameter mapping, rebuild the mapped argument vector, substitute into the atomic expression, force the result to a `bool` constant expression, and cache the outcome. Disjunction handling deliberately suppresses unsatisfaction diagnostics on each branch until both fail, then replays explanation on the chosen failure path.

Requires-expressions partly bypass ordinary normalization. `tsubst_requires_expr` and its requirement-specific helpers substitute each simple, type, compound, and nested requirement in unevaluated context. `finish_requires_expr`, `finish_simple_requirement`, `finish_type_requirement`, `finish_compound_requirement`, and `finish_nested_requirement` build the AST forms that later evaluation consumes.

Constraint comparison and ordering are layered on top of normalization. `equivalent_constraints` compares stored `CONSTRAINT_INFO`, while `strictly_subsumes`, `ttp_subsumes`, `more_constrained`, and `at_least_as_constrained` normalize both sides and invoke subsumption checks to support template partial ordering and "more constrained" selection.

Diagnostics are mostly replay-based. Quiet evaluation is preferred during ordinary satisfaction. If that yields `error_mark_node` or a false atomic result with explanation enabled, the file replays the same path noisily. `diagnose_atomic_constraint`, `diagnose_trait_expr`, `maybe_diagnose_standard_trait`, and `diagnose_constraints` generate higher-quality messages, including special handling for standard traits and a depth limit controlled by `-fconcepts-diagnostics-depth`.

## Dependencies

This file sits deep inside the GCC C++ frontend and depends on core tree and template machinery from headers such as `cp-tree.h`, `decl.h`, `type-utils.h`, `tree-inline.h`, `c-family/c-common.h`, and `cp-objcp-common.h`. It relies heavily on existing substitution and constant-evaluation helpers like `tsubst_expr`, `tsubst_template_args`, `coerce_template_parms`, `maybe_constant_value`, `cxx_constant_value`, `cp_tree_equal`, and template-argument utilities.

It also depends on GCC infrastructure for time accounting and garbage-collected caches, notably `timevar.h`, `hash-set.h`, `hash_table`, `hash_map`, and GTY annotations, as well as diagnostic and source-location facilities routed through `input.h`, `intl.h`, and the generic C++ diagnostic engine.

## Integration Points

`constraint.cc` is used by the parser and semantic analysis when constrained declarations, shorthand constrained parameters, concept-ids, or requires-expressions are encountered. The parser-side builders call the `finish_*requirement` and `finish_constraint_*` helpers to produce AST nodes.

During template instantiation and overload resolution, other frontend code consults `constraints_satisfied_p`, `evaluate_concept_check`, `more_constrained`, and related APIs to decide whether candidates participate and how partial ordering should break ties.

The file also integrates with declaration metadata through `CONSTRAINT_INFO` storage. `set_constraints` and `remove_constraints` let declaration-building code attach or clear associated constraints, and later passes query those constraints through normalization and satisfaction entry points.

## Risks

Constraint behavior is sensitive to context and caching. The file explicitly tracks potentially unstable results when incomplete types or undeduced return types interfere with satisfaction. Any bug in that heuristic can produce order-dependent diagnostics or stale cached answers.

Normalization depends on correct selection of the "most general" template and correct parameter remapping across regenerated lambdas, inherited constructors, friend declarations, and placeholder `auto` levels. Errors here would manifest as wrong subsumption, spurious ambiguity, or satisfied constraints becoming unsatisfied after instantiation.

Diagnostics are intentionally replayed from quiet evaluation. That improves usability but makes the code path subtle: replay must preserve enough context to explain the right failing atom without instantiating extra noise or repeating errors indefinitely. The explicit recursion-depth guard shows this is already a practical concern.

## Test/Build Signals

The file is instrumented with `auto_timevar` markers such as `TV_CONSTRAINT_NORM` and `TV_CONSTRAINT_SAT`, which signals that normalization and satisfaction are recognized compile-time hot paths.

There are many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` checks around tree shape, parameter mapping length, recursion state, and cache invariants. That suggests the GCC checking build is important for catching frontend corruption here.

The unit ends with `#include "gt-cp-constraint.h"`, so it participates in GCC's GTY garbage-collection metadata generation. The use of GTY-managed caches and declaration maps is itself a build signal: these data structures are intended to persist across frontend work without manual lifetime management.
