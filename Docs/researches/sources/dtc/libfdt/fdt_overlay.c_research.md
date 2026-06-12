# Research: sources/dtc/libfdt/fdt_overlay.c

## Purpose
`fdt_overlay.c` implements `libfdt`'s device-tree overlay algorithm: retargeting overlay fragments, fixing phandles and references, merging nodes and properties, and updating the base tree's exported symbols.

## Important APIs/Data Structures
- `fdt_overlay_target_offset()` resolves a fragment target using either `target` phandle or `target-path`.
- `overlay_adjust_local_phandles()` and `overlay_update_local_references()` shift overlay-local phandles and fixup references by the base-tree maximum.
- `overlay_fixup_phandles()` consumes `/__fixups__` in the overlay and `/__symbols__` in the base to resolve external references.
- `overlay_prevent_phandle_overwrite()` rewrites conflicting overlay phandles so they do not clobber existing base phandles.
- `overlay_merge()` and `overlay_apply_node()` perform the actual recursive property/node merge.
- `overlay_symbol_update()` extends the base `/__symbols__` node after a successful merge.
- `fdt_overlay_apply()` is the public orchestration entry point.

## Control Flow
`fdt_overlay_apply()` probes both blobs, finds the base tree's maximum phandle, shifts all overlay-local phandles by that delta, updates local fixup references, resolves external fixups against the base tree, normalizes conflicting phandles, merges each fragment's `__overlay__` subtree into the chosen base target, and finally updates `/__symbols__` so later overlays can reference the newly merged content. On both success and failure it deliberately destroys the overlay magic, and on failure it also destroys the base blob magic because the merge may have left it inconsistent.

## Dependencies
This file sits on top of nearly all other `libfdt` layers: read-only lookup, read-write mutation, in-place property updates, phandle search, path construction, and error handling. It also relies on DTC's overlay conventions such as `__fixups__`, `__local_fixups__`, and `__symbols__`.

## Integration Points
This is the implementation behind the `fdtoverlay` utility and any embedded consumer using `fdt_overlay_apply()`. It also depends on DTC-generated overlay metadata being present and correctly formed.

## Risks
The algorithm is intentionally destructive: both the overlay blob and possibly the base blob are invalidated if something goes wrong after mutation begins. The implementation is complex and highly recursive, with many failure cases around malformed fixup strings, conflicting phandles, symbol updates, and missing fragment metadata. Correctness also depends on DTC emitting compatible overlay metadata structures.

## Test/Build Signals
The file is always compiled into `libfdt`. Practical validation comes from overlay-focused integration tests and from the `fdtoverlay` CLI, which is the main direct consumer in this subset.
