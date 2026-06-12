# Research: sources/gcc/gcc/rust/checks/errors/rust-hir-pattern-analysis.h

## Purpose
Declares the HIR pattern-analysis subsystem: the `PatternChecker` HIR pass, the `check_match_usefulness` entry point, and the matrix/witness data structures used for match exhaustiveness analysis.

## Important APIs/data structures
- `check_match_usefulness(...)` is the externally visible semantic hook for validating a typed `HIR::MatchExpr`.
- `PatternChecker : public HIR::HIRFullVisitor` is the whole-crate visitor that locates match expressions.
- `IntRange` is the scalar payload for integer-range constructors.
- `Constructor` encapsulates the head constructor space of patterns and provides ordering, coverage, and textual rendering.
- `DeconstructedPat` stores constructor, arity, subfields, and locus for lowered patterns.
- `PatOrWild`, `PatStack`, `MatrixRow`, and `Matrix` represent the standard pattern matrix used by recursive splitting/specialization.
- `PlaceInfo` binds matrix columns back to `TyTy::BaseType*`.
- `MatchArm`, `WitnessPat`, and `WitnessMatrix` model guard information and uncovered-example reconstruction.

## Control flow
The header describes a two-stage analysis design:
- `PatternChecker` walks HIR and triggers analysis at match sites.
- Lowered patterns are inserted into `Matrix` rows.
- Recursive specialization operates on `Matrix`/`PlaceInfo` pairs.
- Witnesses are rebuilt through `WitnessMatrix` after recursion unwinds.

## Dependencies
- HIR expression and visitor headers.
- Type-check and `TyTy` interfaces.
- `optional.h` for `tl::optional`.
- Immutable resolution context for implementation-side path handling.
- GCC system utilities and diagnostics infrastructure through `rust-system.h`.

## Integration points
- Designed to sit between completed typing and user diagnostics.
- The representation is generic enough that more pattern forms could be added without changing the external `check_match_usefulness` signature.
- The visitor/pass interface allows this checker to live alongside other HIR semantic passes with the same crate-wide entry style.

## Risks
- Many classes expose mutable containers and value-copying APIs (`get_pats_clone`, vector returns), which simplifies recursion but can amplify allocation cost on large matches.
- The type stores raw `TyTy::BaseType*` pointers everywhere; lifetime/ownership is external and assumed stable.
- `using namespace HIR;` inside the header broadens namespace pollution for includers.

## Test/build signals
- The declarations imply separate test surfaces for visitor triggering, lowering correctness, constructor coverage relations, and witness rendering.
- The presence of `to_string()` methods on nearly every analysis class indicates internal debugging and unit-style validation are expected to rely on textual snapshots.
