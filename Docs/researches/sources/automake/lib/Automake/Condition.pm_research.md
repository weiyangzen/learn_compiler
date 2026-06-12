# Research: sources/automake/lib/Automake/Condition.pm

## Purpose
This module models conjunctions of Automake conditionals and provides set-like algebra used to reason about conditional variable and rule definitions.

## Important APIs/data structures
- Construction and exported helpers: `new Automake::Condition`, constants `TRUE` and `FALSE`, and utility functions `reduce_and` and `reduce_or`.
- Core methods include `merge`, `merge_conds`, `strip`, `conds`, `false`, `true`, `string`, `human`, `subst_string`, `true_when`, `redundant_wrt`, `implies_any`, `not`, and `multiply`.
- `%_condition_singletons` interns condition objects so logically identical conjunctions share the same Perl reference.

## Control flow
`new` normalizes incoming condition strings, splits shorthand space-delimited lists, collapses contradictions to `FALSE`, removes `TRUE`, and interns the result. Higher-level methods then perform logical operations by combining or filtering the underlying condition set. Rendering methods cache string, human-readable, and `@COND@` substitution forms. `true_when`, `redundant_wrt`, and `implies_any` provide implication checks used for reduction. `reduce_and` and `reduce_or` eliminate logically redundant conditions from conjunction and disjunction lists, while `not` and `conditional_negate` derive negated atomic pieces.

## Dependencies
- Pure Perl aside from `Carp` and `Exporter`.
- Designed to interoperate conceptually with `Automake::DisjConditions`, though it avoids a hard dependency.

## Integration points
Automake uses this abstraction when tracking nested `AM_CONDITIONAL` scopes for variables and rules. The `subst_string` method is particularly important for emitting condition-specific text into generated `Makefile.in` files.

## Risks
- The module intentionally only models conjunctions; callers needing disjunctions must use lists or a different abstraction and can misuse the API if they forget that limit.
- Object interning means identity equality is meaningful, but only if all conditions are created through this module's constructor.
- The negation path returns a list of conditions rather than a single condition object, which is easy to misuse.

## Test/build signals
- Signals are logical invariants: contradictory inputs collapse to `FALSE`, empty inputs become `TRUE`, identical condition sets reuse the same object, and reduction helpers preserve conjunction/disjunction semantics while shrinking the set.
