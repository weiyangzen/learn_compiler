# Research: sources/dtc/libfdt/fdt_wip.c

## Purpose
`fdt_wip.c` contains limited in-place mutation helpers for already allocated properties and node/property invalidation via `FDT_NOP` tombstones.

## Important APIs/Data Structures
- `fdt_setprop_inplace_namelen_partial()` writes a bounded byte range into an existing property value.
- `fdt_setprop_inplace()` is the equal-size full-property wrapper.
- `fdt_nop_property()` and `fdt_nop_node()` overwrite existing serialized records with `FDT_NOP` tags instead of compacting the blob.
- Internal `fdt_node_end_offset_()` locates the end of a node subtree.

## Control Flow
The in-place setters first resolve the target property through writable lookup helpers, validate that the requested write fits within the current property length, and then memcpy directly into the blob. The NOP helpers locate the property or node range and iterate cell-by-cell writing `FDT_NOP` tags across the region.

## Dependencies
The file sits between the read-only lookup layer and the read-write editing layer. It uses writable property accessors plus low-level pointer helpers from `libfdt_internal.h`.

## Integration Points
Overlay fixup code uses the in-place property write path because it needs to patch phandle values without resizing properties. NOP helpers complement the full splice-based deletion APIs in `fdt_rw.c`.

## Risks
These helpers cannot grow data; they are only safe when the caller already knows the payload fits. NOP-based deletion leaves dead space in the structure block until a later `fdt_pack()`, so callers must understand the difference between logical deletion and compaction.

## Test/Build Signals
The file is a normal `libfdt` source and is exercised indirectly by overlay application and any consumer using in-place property updates or NOP deletion.
