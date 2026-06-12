# Research: sources/automake/lib/Automake/DisjConditions.pm

## Purpose
Represents a disjunction of `Automake::Condition` objects and gives Automake a canonical way to reason about where variables and rules are defined. It is the condition algebra layer used by higher-level item tracking.

## Important APIs/Data Structures
`new` interns condition sets in `%_disjcondition_singletons`, so equivalent sets share identity and can be compared by reference. Core query methods are `conds`, `one_cond`, `false`, `true`, `string`, and `human`. Transform methods are `merge`, `multiply`, `invert`, `simplify`, `sub_conditions`, and `ambiguous_p`.

## Control Flow
Construction filters out false conjuncts, sorts remaining conditions, computes a canonical string key, and either reuses or creates an object. `invert` computes the complement through repeated products of negated conjunctions and caches the result. `sub_conditions` intersects an incoming condition with all stored branches, strips the requested subcondition, and rebuilds a reduced disjunction. `ambiguous_p` checks exact duplicates first, then containment relations between existing and new conditions.

## Dependencies
Directly depends on `Automake::Condition` for `TRUE`, `FALSE`, conjunction multiplication, negation, implication checks, and stringification. Uses `Carp` for internal type assertions.

## Integration Points
`Automake::Item` uses it to summarize the conditions under which an item exists. `Automake::Variable` and `Automake::Rule` rely on it for ambiguity detection, conditional append handling, and “defined everywhere?” reasoning. `sources/automake/lib/Automake/local.mk` distributes the module as part of Automake’s private Perl library set.

## Risks
The singleton cache is process-global and can grow with condition diversity. Correctness depends on `Automake::Condition` canonicalization and implication logic being stable. `invert` can expand combinatorially for large condition sets, so pathological conditional trees may be expensive.

## Test/Build Signals
The file carries POD examples for `merge`, `multiply`, `invert`, and `sub_conditions`, which signal intended semantics even without executable tests in this subset. Thread awareness is explicit via `CLONE`, indicating the module is expected to survive Perl ithread cloning. Packaging is driven by `dist_perllib_DATA` in `sources/automake/lib/Automake/local.mk`.
