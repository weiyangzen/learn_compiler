# Research: sources/gcc/gcc/warning-control.cc

## Purpose
`warning-control.cc` provides fine-grained warning suppression and propagation utilities for GCC trees and GIMPLE statements. It connects the per-node `no_warning` bit with the richer location-indexed `nowarn_map` specification bitmap.

## Important APIs/data structures
- Internal accessors overloaded for `tree` and `gimple *`:
  - `get_no_warning_bit`
  - `set_no_warning_bit`
  - `get_location`
  - `get_nowarn_spec`
- Public queries:
  - `warning_suppressed_p(const_tree, opt_code)`
  - `warning_suppressed_p(const gimple *, opt_code)`
  - `bool has_warning_spec(const_tree)`
  - `unsigned get_warning_spec(const_tree)`
- Public mutation:
  - `suppress_warning(tree, opt_code, bool)`
  - `suppress_warning(gimple *, opt_code, bool)`
  - `copy_warning(...)` overloads for tree/tree, tree/gimple, gimple/tree, gimple/gimple
  - `put_warning_spec(tree, unsigned)`
- External types/functions used heavily:
  - `nowarn_spec_t`
  - `nowarn_map`
  - `suppress_warning_at`
  - `put_warning_spec_at`

## Control flow
- The file first abstracts over the two supported IR node kinds: trees store the flag in `expr->base.nowarning_flag`, while GIMPLE stores it in `stmt->no_warning`.
- Location extraction is then normalized so later logic can key all precise suppression state by `location_t`.
- `get_nowarn_spec` is the critical bridge:
  - reject reserved locations;
  - reject nodes whose simple no-warning bit is clear;
  - if both pass, consult `nowarn_map` for a bitmap of suppressed diagnostics at that location.
- `warning_suppressed_p` checks the location-specific bitmap when present, otherwise falls back to the coarse no-warning bit.
- `suppress_warning` updates location-specific suppression via `suppress_warning_at`, then ensures the node bit is set if any suppression is active.
- `copy_warning` templated logic preserves both the coarse bit and any per-location bitmap when moving information between expressions/statements. If the destination has a reserved location, precise dispositions are necessarily lost.
- The tail helpers are for tree streaming: `get_warning_spec` serializes the bitmap, and `put_warning_spec` rehydrates it for an imported tree.

## Dependencies
- Depends on GCC front/middle-end node definitions in `tree.h` and `gimple.h`.
- Uses `gcc-diagnostic-spec.h` for `nowarn_spec_t`, `opt_code`, and map helpers.
- Includes `cgraph.h` and `hash-map.h`, reflecting linkage to shared diagnostic-state infrastructure.

## Integration points
- Consumers include diagnostics emitters, folders, and transformations that need to suppress or preserve warnings across cloned/replaced IR.
- Serialization hooks (`get_warning_spec`, `put_warning_spec`) integrate with GCC streaming/pch machinery for trees.
- `copy_warning` is particularly important for transformations that replace nodes but must preserve user-visible diagnostic intent.

## Risks
- The design stores precise suppression by source location, so copied nodes with missing or reserved locations lose detail.
- The single no-warning bit can outlive the map entry; the implementation handles this conservatively, but it means suppression state is partly duplicated.
- If a pass rewrites locations carelessly, diagnostic suppressions may drift or become over-broad.

## Test/build signals
- No selftests are embedded here.
- There are defensive `gcc_assert` and `gcc_checking_assert` checks around map/bit consistency.
- The overloaded tree/GIMPLE helpers are a build signal: changes to node field layouts (`nowarning_flag`, `no_warning`) would break this file immediately.
