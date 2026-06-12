# Research: sources/gcc/gcc/spellcheck.h

## Purpose
Defines the public spellchecking API plus the reusable `best_match` template that selects the closest meaningful candidate for arbitrary string-like types.

## Important APIs/Data Structures
- Declares both `get_edit_distance` overloads, `find_closest_string`, and `get_edit_distance_cutoff`.
- `edit_distance_t` and `MAX_EDIT_DISTANCE` define the scoring type and sentinel.
- `edit_distance_traits<T>` is the customization point for string-like types.
- `best_match<GoalType, CandidateType>` caches goal metadata, tracks the best candidate, and applies prefilters before computing full edit distance.

## Control Flow
`best_match::consider` first derives a lower bound from length difference, rejects obviously bad candidates, asks `get_cutoff` whether the candidate could ever be meaningful, and only then computes the exact distance. Ties prefer candidates that add a trailing `=` when the goal lacks one, reflecting GCC option-name UX. `get_best_meaningful_candidate` finally suppresses distance-zero “did you mean the same thing?” suggestions and candidates beyond the cutoff.

## Dependencies
Relies on `strlen`, `abs`, GCC assertions, and the out-of-line edit-distance functions implemented in `spellcheck.cc`. The template assumes valid `edit_distance_traits` specializations are available for all used types.

## Integration Points
This header is the shared matching framework for plain strings, tree identifiers, and any future string-like GCC object. It centralizes both performance shortcuts and user-facing suggestion policy.

## Risks
The quality of pruning depends heavily on the cutoff heuristic; changing it affects diagnostics across multiple subsystems. The tie-break for trailing `=` is deliberately specialized, so future maintainers should be careful not to generalize it into unrelated domains. Template misuse without a matching traits specialization will fail at compile time rather than degrade gracefully.

## Test/Build Signals
No standalone tests live here, but almost every behavioral branch is exercised by `spellcheck.cc` and `spellcheck-tree.cc` selftests because those tests instantiate `best_match` directly.
