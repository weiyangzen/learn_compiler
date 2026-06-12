# Research: sources/coccinelle/parsing_cocci/dpll.ml

## Purpose
`dpll.ml` is a compact SAT solver implementing a basic DPLL algorithm over a simple CNF encoding. The file is currently unused according to its own comment, but it preserves a standalone satisfiability utility inside the parsing subsystem.

## Important APIs/Data Structures
- Type aliases model CNF directly: `positive_literal`, `negative_literal`, `clause = string list * string list`, and `formula = clause list`.
- `evaluate` applies one variable assignment to a formula by dropping satisfied clauses and removing falsified literals.
- `unit_propagation` repeatedly resolves singleton clauses.
- `pure_literals` identifies variables that appear with only one polarity and assigns them greedily.
- `dpll` is the exported recursive satisfiability check.

## Control Flow
- `dpll` normalizes the current formula through unit propagation and pure-literal elimination.
- It returns `true` on the empty formula and `false` if an empty clause appears.
- Otherwise it chooses the first available literal and recursively branches on both truth assignments.

## Dependencies
- Only non-local dependency is `Common.minus_set` and `Common.union_set`.
- No coupling to `Ast_cocci` or parser state appears here.

## Integration Points
- None are active in the listed files; the module is isolated and not wired into the visible parsing pipeline.
- The comment suggests it is intentionally retained for future or optional use rather than dead code by accident.

## Risks
- Variable selection is naive, so performance will degrade badly on larger formulas.
- The representation splits positive and negative literals into two lists per clause, which is simple but easy to misuse if callers do not maintain CNF invariants.
- Because it is unused, regression pressure is likely low.

## Test/Build Signals
- Small deterministic unit tests are straightforward: satisfiable, unsatisfiable, unit-only, and pure-literal-heavy formulas.
- Since the module is self-contained, compile success gives limited assurance beyond type correctness.
