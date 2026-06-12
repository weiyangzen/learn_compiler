# Research: sources/gcc/gcc/objc/objc-map.cc

## Purpose
`objc-map.cc` provides the out-of-line storage-management logic for the Objective-C frontend hash map: allocating GC-managed tables, tuning load factors, and resizing/rehashing entries when insertions overflow the current load budget.

## Important APIs/data structures
- `next_power_of_two(size_t x)`: internal helper ensuring table sizes stay powers of two, which makes bucket selection a bit-mask operation.
- `objc_map_alloc_ggc(size_t initial_capacity)`: allocates and initializes a GC-managed `objc_map_private`.
- `objc_map_set_maximum_load_factor` and `objc_map_maximum_load_factor`.
- `objc_map_private_resize(objc_map_t map, size_t new_number_of_slots)`: rehashes old arrays into new arrays.
- `objc_map_private_grow(struct objc_map_private *map)`: doubles the slot count through `objc_map_private_resize`.

## Control flow
- Allocation path:
  - round requested capacity up to a power of two;
  - initialize `number_of_slots`, `mask`, default load factor 70, and cached max occupancy;
  - allocate cleared `slots` and `values` arrays under GCC GC.
- Tuning path:
  - `objc_map_set_maximum_load_factor()` only changes the factor while the map is empty, preventing silent changes after data has already been placed relative to an old threshold.
- Resize path:
  - ensure target slot count is large enough for current occupancy;
  - power-of-two normalize it;
  - allocate new cleared arrays and recompute mask/load threshold;
  - walk old slots and reinsert non-empty entries using the same increasing-step probe sequence used by the inline lookup/update logic;
  - free old arrays with `ggc_free`.

## Dependencies
- Includes `tree.h` and `objc-map.h`.
- Relies on GCC garbage-collected allocation helpers such as `ggc_cleared_alloc`, `ggc_cleared_vec_alloc`, and `ggc_free`.
- Uses the same identifier-hash probing model exposed inline in the header.

## Integration points
- Complements the inline APIs in `objc-map.h`; callers normally see a single map abstraction split across header and implementation.
- `objc_map_put()` in the header calls `objc_map_private_grow()` from this file when load reaches the cached threshold.
- Generated GTY support is included through `gt-objc-objc-map.h`.

## Risks
- `OUT_OF_MEMORY` aborts the process immediately, which is simple but gives no structured recovery path.
- Rehashing logic must stay exactly compatible with the inline probe order in the header; any drift would cause lookups to fail after resize.
- The load-factor setter silently ignores requests after insertion has begun, which is safe but easy for callers to misunderstand.

## Test/build signals
- No tests are embedded here.
- Build signal comes from successful linkage with users of the inline map API and GTY-generated support.
- Resize correctness is the main behavioral surface: successful compilation alone does not validate probe-chain preservation.
