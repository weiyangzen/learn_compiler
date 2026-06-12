# Research: sources/bison/src/AnnotationList.h

- Purpose: Declares the IELR annotation structure that records how an LR(0) state's isocores can contribute to downstream inadequacies such as conflicts.
- Important APIs/data structures: `AnnotationIndex`; `struct AnnotationList` with `next`, `inadequacyNode`, and trailing `contributions[1]`; public entry points `AnnotationList__compute_from_inadequacies`, `AnnotationList__debug`, `AnnotationList__computeLookaheadFilter`, and `AnnotationList__computeDominantContribution`.
- Control flow: The interface supports a pipeline of building annotations from manifesting inadequacies, propagating them backward to predecessors, deriving per-item lookahead filters, and finally asking which contribution dominates for a concrete isocore lookahead set.
- Dependencies: `bitsetv.h`, `Sbitset.h`, `InadequacyList.h`, and `state.h`.
- Integration points: This header is the contract between IELR inadequacy discovery and later state-splitting or merge-compatibility logic that needs compact contribution summaries.
- Risks: `NULL` in `contributions[i]` has semantic meaning as an "always" contribution, so callers cannot treat it as missing allocation; the layout also relies on obstack-style trailing allocation rather than a separately sized vector.
- Test/build signals: The header embeds extensive preconditions and postconditions, which act as the main correctness guide for callers even though there is no build-time instrumentation in the declarations themselves.
