# Research: sources/gcc/gcc/gcc-diagnostic-spec.cc

## Purpose
`gcc-diagnostic-spec.cc` implements per-location warning suppression in a language-independent way. It maps concrete source locations to coarse warning-group bitsets so front ends and the middle end can disable or re-enable warnings on specific expressions/statements.

## Important APIs/data structures
- `nowarn_spec_t` is the warning-group bitset abstraction declared in `gcc-diagnostic-spec.h`; its constructor from `opt_code` maps specific warning options into coarse groups such as `NW_ACCESS`, `NW_LEXICAL`, `NW_NONNULL`, and `NW_OTHER`.
- `GTY(()) nowarn_map_t *nowarn_map` is the garbage-collected hash map from `location_t` to `nowarn_spec_t`.
- Public functions in this file are `warning_suppressed_at`, `suppress_warning_at`, `put_warning_spec_at`, and `copy_warning`.

## Control flow
- `nowarn_spec_t::nowarn_spec_t(opt_code)` collapses many GCC warning options into a smaller bitset classification. `all_warnings` maps to all bits set, `no_warning` maps to zero, and unmapped options fall into `NW_OTHER`.
- `warning_suppressed_at` rejects reserved locations, returns `false` when no map exists, otherwise loads the stored bitset for the location and tests overlap with the requested option’s group bitset.
- `suppress_warning_at` either inserts/updates the location’s bitset when suppression is being enabled or masks/removes entries when suppression is being disabled. The map is lazily created with `create_ggc`.
- `put_warning_spec_at` writes raw bits directly for a location, removing the location entry if the resulting bitset is empty.
- `copy_warning` copies suppression state from one location to another unless the destination is a reserved location; if the source lacks an entry, it removes any destination entry.

## Dependencies
- GCC core and tree/backend headers: `backend.h`, `tree.h`, `cgraph.h`.
- Data structures: `bitmap.h`, `hash-map.h`.
- Option metadata from `pretty-print.h` and `options.h`.
- Garbage-collected allocation via `create_ggc` and GTY annotations.

## Integration points
- Called by diagnostic producers and source-transforming code that needs warning state to follow AST or GIMPLE/RTL location movement.
- The `opt_code` to bit-group mapping is a shared contract with GCC’s option tables; new warnings can require updates here to get sensible per-location suppression behavior.
- `nowarn_map` is global process state within a compilation, so all users of diagnostic suppression consult the same location map.

## Risks
- The warning-group mapping is intentionally coarse and comment-marked as experience-based; new options may be misclassified into `NW_OTHER`, causing suppression to be broader or narrower than users expect.
- Reserved-location assertions make callers responsible for sanitizing locations before mutation or query.
- Because the storage is keyed only by `location_t`, location reuse or copying without `copy_warning` can drop intended suppression semantics.

## Test/build signals
- There are no local selftests; correctness is inferred from warning behavior in compiler tests that exercise suppression pragmas/attributes and copied locations.
- The GTY-annotated `nowarn_map` and `create_ggc` use show this state participates in GCC’s garbage-collected memory model.
- A successful build requires the option enum values referenced in the large `switch` to remain valid.
