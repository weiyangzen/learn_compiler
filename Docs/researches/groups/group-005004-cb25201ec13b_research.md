## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangeConstraintManager.cpp`
Purpose: concrete `RangedConstraintManager` implementation for Clang Static Analyzer that represents symbolic integer constraints as persistent `RangeSet`s, then augments them with symbolic equality/disequality tracking via `EquivalenceClass`. It both narrows states on branch assumptions and infers extra facts from symbolic expressions.

Important symbols/configuration:
- `OperatorRelationsTable`: hard-coded tri-state comparison implication table for `<, >, <=, >=, ==, !=`; used to infer branch truth from prior comparison facts.
- `RangeSet` and `RangeSet::Factory`: persistent normalized range-set algebra (`add`, `unite`, `intersect`, `negate`, `castTo`, `deletePoint`). Handles wraparound/inverted ranges and integer type pinning with `APSIntType`.
- ProgramState traits:
  - `ClassMap`: `SymbolRef -> EquivalenceClass`
  - `ClassMembers`: `EquivalenceClass -> SymbolSet`
  - `ConstraintRange`: `EquivalenceClass -> RangeSet`
  - `DisequalityMap`: `EquivalenceClass -> ClassSet`
- `EquivalenceClass`: union-find-like immutable abstraction for equal symbols, with merge, disequality propagation, dead-member cleanup, and simplification/fixpoint re-assumption.
- `SymbolicRangeInferrer`: derives approximate ranges from symbol structure and stored constraints, with special handling for negation, commuted ops, comparisons, equalities, `!=`, `|`, `&`, `%`.
- `ConstraintAssignor`: writes new constraints back into state and propagates implied equalities/disequalities or extra assumptions such as `a % b != 0 => a != 0`.
- `RangeConstraintManager`: public solver surface implementing `assumeSym*`, `checkNull`, value queries, dead-binding cleanup, and JSON/debug printing.

Dependencies:
- Heavy use of `ProgramState` persistent maps/sets, `APSIntType`/`BasicValueFactory`, symbolic expression hierarchy (`SymExpr`, `SymIntExpr`, `SymSymExpr`, `UnarySymExpr`), and `SValBuilder`.
- Depends on LLVM persistent containers and folding sets for canonicalized `RangeSet` storage.

Integration role:
- This is the main range solver for path-sensitive symbolic execution in Clang SA.
- `getRange()` calls `SymbolicRangeInferrer`, so raw stored constraints are only part of the effective domain; inferred facts from expression structure, equality classes, and comparison history are folded in at query time.
- `setRange()` routes through `ConstraintAssignor`, so updates may rewrite multiple classes/symbols, not just the target one.
- `removeDeadBindings()` maintains solver-state hygiene as symbols die across paths.

Risks:
- Precision/performance tension is explicit: recursive inference over nested expressions has TODOs for laziness/caching and may become expensive.
- `EquivalenceClass::simplify()` can recurse via `reAssume()` to a fixpoint; comments acknowledge potentially quadratic behavior in class count.
- Comparison implication logic depends on `BinaryOperatorKind` ordering (`static_assert`) and hand-maintained truth tables.
- Type-handling is subtle: truncation, sign-conversion, wraparound, `MIN` negation, and cross-signed `!=` reasoning are all correctness-sensitive areas.
- Equality merging currently refuses cross-canonical-type classes; comments note missing symbolic-cast modeling.
- Some range reasoning is intentionally coarse (`fillGaps`, default `infer(T)` fallback), so consumers must expect over-approximation.

Study notes:
- Read in this order: `RangeSet::Factory` algebra -> `EquivalenceClass` state model -> `SymbolicRangeInferrer` -> `ConstraintAssignor` -> `RangeConstraintManager::assumeSym*`.
- Key invariant: stored constraints are attached to equivalence classes, not individual symbols.
- Watch how “truthiness” is encoded: false is concrete zero, true is “non-zero range”, and boolean-like symbolic comparisons get normalized through range constraints.
- The file mixes three layers: low-level interval algebra, relational symbolic facts, and state-lifecycle management; understanding their boundaries is critical.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/RangedConstraintManager.cpp`
Purpose: shared front-end logic for range-based constraint solvers. It rewrites symbolic assumptions into normalized comparisons/range queries, strips simple additive adjustments, and delegates the actual narrowing to subclass hooks such as `assumeSymEQ`, `assumeSymLT`, and inclusive-range variants.

Important symbols/configuration:
- `RangedConstraintManager::assumeSym`: top-level dispatcher for boolean assumptions on symbols/symbolic expressions.
  - `SymbolData` falls back to opaque handling.
  - `SymIntExpr` comparison ops become `assumeSymRel(lhs, op, rhs)`.
  - Non-comparison `SymIntExpr` becomes compare-to-zero.
  - `SymSymExpr` pointer comparisons are rewritten into subtraction against zero.
  - Equality ops on non-pointers are canonicalized to a `BO_EQ` symbolic expression, then expressed as equality/disequality to zero.
- `assumeSymInclusiveRange`: normalizes range checks, computes wraparound/adjustment, converts bounds to a common comparison type, then delegates to subclass range hooks.
- `assumeSymUnsupported`: conservative fallback for integral symbols by translating truthiness to `!= 0` or `== 0`.
- `assumeSymRel`: common path for comparison ops; handles `(cmp-expr) ==/!= 0` simplification, wraparound type selection, additive adjustment extraction, type conversion, and dispatch to subclass methods.
- `computeAdjustment`: rewrites `sym +/- const` into base symbol plus modular adjustment.
- Utility helpers `simplifyToSVal` and `simplify` call `SValBuilder::simplifySVal` before solving.

Dependencies:
- Depends on `ProgramState`, `RangedConstraintManager` interface, `BasicValueFactory`, `APSIntType`, `SymbolManager`, symbolic expression classes, and `SValBuilder`.
- Assumes subclass implementations in files like `RangeConstraintManager.cpp` provide the actual range-set semantics.

Integration role:
- This file is the normalization layer between generic analyzer assumptions and the concrete range solver.
- It centralizes expression rewriting so subclasses only solve primitive symbolic relations against constants or inclusive ranges.
- Pointer equality/relational handling is intentionally transformed into pointer-difference constraints, aligning pointer reasoning with integer range machinery.

Risks:
- Correctness depends on subtle normalization choices: pointer comparison reversal, canonical equality construction, and signed/unsigned adjustment coercion.
- Only very limited symbolic shapes are normalized; anything else drops to opaque `!= 0` / `== 0`, which preserves soundness but loses precision.
- `computeAdjustment` only handles a single top-level `+`/`-` constant form.
- Comments note missing support for some comparisons such as `<=>` and richer `Loc <> NonLoc` reasoning.

Study notes:
- Treat this as the adapter layer above the concrete solver.
- The key mental model is: simplify symbol -> peel additive constant -> choose comparison type -> dispatch to primitive range operation.
- The canonicalization of equality to a `BO_EQ` symbol plus comparison to zero is important because downstream code can reason about one symbolic form instead of many.
