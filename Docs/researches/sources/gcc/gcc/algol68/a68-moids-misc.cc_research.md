# Research: sources/gcc/gcc/algol68/a68-moids-misc.cc

## Purpose
This is the main semantic utility file for Algol 68 modes. It implements mode construction, normalization, SOID handling, equality and coercion predicates, balancing logic for clauses/unions, C-interop admissibility checks, and parse-tree coercion insertion.

## Important APIs/Data Structures
Mode-construction helpers include `a68_absorb_series_pack`, `a68_make_series_from_moids`, `a68_absorb_related_subsets`, `a68_absorb_series_union_pack`, and `a68_make_united_mode`.
SOID helpers include `a68_make_soid`, `a68_free_soid_list`, `a68_add_to_soid_list`, and `a68_pack_soids_in_moid`.
Mode-shape helpers include `a68_is_equal_modes`, `a68_is_deprefable`, `a68_depref_once`, `a68_depref_completely`, `a68_deproc_completely`, `a68_derow`, and `a68_is_rows_type`.
Coercion analysis is built around `a68_is_softly_coercible`, `weakly`, `meekly`, `firmly`, `strongly`, `a68_basic_coercions`, and the umbrella `a68_is_coercible`.
Balancing and mode selection use `a68_is_balanced`, `a68_get_balanced_mode_or_no_mode`, `a68_get_balanced_mode`, and `a68_determine_unique_mode`.
Tree-rewriting helpers include `a68_make_coercion`, `a68_make_rowing_coercion`, `a68_make_uniting_coercion`, `a68_make_depreffing_coercion`, `a68_make_void`, and `a68_make_strong`.

## Control Flow
The file is mostly predicate and normalization logic, but several algorithms are recursive and layered.
Union/series normalization repeatedly flattens nested pack structures until no further absorption is possible.
Coercion checks proceed by increasing strength: equality, depref/deproc chains, uniting, rowing, widening, and special transput/rows cases.
Balancing scans union packs for a fulcrum mode that all alternatives can coerce to, optionally considering deeper depref levels.
Coercion insertion mirrors the analysis predicates by rewriting parse-tree nodes with explicit coercion attributes in the order required by the language’s strong-context semantics.

## Dependencies
This file depends on global mode objects, postulate/equivalence infrastructure, diagnostics from `a68-moids-diagnostics.cc`, and many parser/tree-manipulation helpers from `a68.h`.
It is semantic infrastructure rather than lowering infrastructure, but lowering relies on its annotations.

## Integration Points
Parsing and semantic analysis use these routines to determine whether constructs are well-typed, how clauses balance, and which explicit coercion nodes need to be inserted before lowering.
Lowering modules then consume those inserted coercion nodes through the dispatcher in `a68-low.cc`.

## Risks
This file encodes a large fraction of the language’s type and coercion semantics, so small changes have wide blast radius.
Many algorithms rely on subtle distinctions between deflexing modes (`FORCE_DEFLEXING`, `SAFE_DEFLEXING`, `ALIAS_DEFLEXING`), making regressions easy if equality or coercion logic is simplified carelessly.
Error recovery is permissive in some places, such as treating ill-defined modes as coercible to avoid cascaded failures, which is useful diagnostically but can hide root causes during debugging.

## Test/Build Signals
Key signals are stable coercion behavior, correct clause balancing, and correct insertion of coercion nodes for widening, rowing, dereferencing, deproceduring, voiding, and uniting.
Negative semantic tests that exercise invalid coercions are especially important because they validate both the predicates here and the diagnostics emitted through the companion diagnostics file.

