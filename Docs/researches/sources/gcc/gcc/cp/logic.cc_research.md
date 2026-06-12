# Research: sources/gcc/gcc/cp/logic.cc

## Purpose
`logic.cc` implements logical normalization and subsumption checks for C++ constraints. It decomposes constraint trees into clause/formula representations, estimates CNF/DNF expansion cost, derives proofs over atomic constraints, and caches subsumption results used by concept and constraint reasoning.

## Important APIs and Data Structures
- `clause`: owns a `std::list<tree>` of terms plus a `hash_set<tree>` of atomic constraints to support deduplication and fast membership queries during proof search.
- `formula`: owns a `std::list<clause>` and tracks the current clause while normalizing a constraint expression.
- `rules { left, right }`: selects sequent-calculus orientation for decomposition and proof derivation.
- Shape predicates: `disjunction_p`, `conjunction_p`, `atomic_p`.
- Cost estimators: `dnf_size_r()`, `cnf_size_r()`, with public wrappers `dnf_size()` and `cnf_size()`.
- Normalization helpers: `replace_term()`, `branch_clause()`, `decompose_conjuntion()`, `decompose_disjunction()`, `decompose_term()`, `decompose_clause()`.
- Proof engine: `derive_proof()` and its helpers for both/either operand handling and atomic proofs.
- Subsumption cache: `subsumption_entry`, `subsumption_hasher`, `subsumption_cache`, `lookup_subsumption()`, `save_subsumption()`.
- Public entry point: `subsumes(tree lhs, tree rhs)`.

## Control Flow
- `subsumes()` handles trivial fast paths first: pointer equality, null/error constraints, and then delegates to `subsumes_constraints_nonnull()`.
- `subsumes_constraints_nonnull()` starts a `TV_CONSTRAINT_SUB` timevar region, checks the memoization table, and compares `dnf_size(lhs)` against `cnf_size(rhs)` to choose the cheaper proof orientation.
- If the left side looks cheaper, it decomposes `lhs` into DNF and checks whether each conjunctive clause implies `rhs` under `left` rules. Otherwise it decomposes `rhs` into CNF and checks whether each disjunctive clause implies `lhs` under `right` rules.
- Decomposition uses `formula f(x)` plus a loop over the current clause. `decompose_clause()` repeatedly rewrites the current term until the clause contains only atomic constraints, either by in-place replacement or by branching the formula.
- Proof derivation then uses `derive_proof()` recursively over the target expression. For atomic constraints it checks `clause::contains()`. For conjunction/disjunction nodes it flips between "both operands" and "either operand" behavior depending on whether the proof runs on the left or right side of the sequent.
- Final results are stored in `subsumption_cache` so repeated comparisons of equivalent constraints do not repeat normalization/proof work.

## Dependencies
- GCC tree and front-end infrastructure: `cp-tree.h`, `tree.h`, `tree-inline.h`, `decl.h`, `type-utils.h`.
- GCC containers and utilities: `hash-set.h`, `vec.h`, `inchash.h`, `wide-int.h`, `timevar.h`.
- Constraint-specific helpers assumed to come from surrounding front-end code: `constraints_equivalent_p()`, `iterative_hash_constraint()`, tree codes like `ATOMIC_CONSTR`, `CONJ_CONSTR`, `DISJ_CONSTR`.
- GC support through `GTY` annotations and `ggc_alloc`.

## Integration Points
- Concept subsumption and partial-ordering logic elsewhere in the C++ front end can call `subsumes()` as a semantic predicate over normalized constraints.
- `TV_CONSTRAINT_SUB` timevar integration means this file contributes directly to GCC's performance accounting for constraint reasoning.
- The hash/equality semantics in `subsumption_hasher` rely on the broader constraint canonicalization/equivalence implementation; mismatches there affect cache hit rates and correctness.
- `debug(clause&)` and `debug(formula&)` integrate with GCC diagnostic dumping infrastructure via `verbatim()`.

## Risks
- CNF/DNF clause growth can be combinatorial. The cost heuristics reduce work but do not eliminate worst-case explosion for adversarial constraint trees.
- `clause` deduplicates only atomic constraints; semantically equivalent but structurally different subexpressions are not merged before decomposition.
- Cache correctness depends on `constraints_equivalent_p()` and `iterative_hash_constraint()` staying aligned. A mismatch could produce missed hits or wrong reuse.
- The proof model assumes the logical tree codes and operand layout are well-formed; malformed trees would quickly violate assertions or produce unsound answers.
- There is a typo in the helper name `decompose_conjuntion`; harmless, but it signals that this file is hand-maintained and easy to overlook during refactors.

## Test/Build Signals
- No explicit test harness exists in the file.
- Strong correctness signals are checking builds and semantic regression tests around concepts, requires-clauses, and constrained overload resolution.
- Performance-sensitive builds can observe `TV_CONSTRAINT_SUB` timing regressions if normalization or caching behavior changes.
- The generated GC include `gt-cp-logic.h` at the end is a build integration point; GTY shape changes must remain compatible with GCC's gengtype pipeline.
