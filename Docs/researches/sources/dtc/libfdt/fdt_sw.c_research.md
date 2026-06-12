# Research: sources/dtc/libfdt/fdt_sw.c

## Purpose
`fdt_sw.c` implements the sequential-write API used to construct a new device tree blob from scratch in a single forward pass.

## Important APIs/Data Structures
- State probes: `fdt_sw_probe_()`, `fdt_sw_probe_memrsv_()`, and `fdt_sw_probe_struct_()`.
- Creation and sizing: `fdt_create_with_flags()`, `fdt_create()`, `fdt_resize()`.
- Reserve-map emitters: `fdt_add_reservemap_entry()` and `fdt_finish_reservemap()`.
- Structure emitters: `fdt_begin_node()`, `fdt_end_node()`, `fdt_property_placeholder()`, and `fdt_property()`.
- `fdt_finish()` converts the in-progress `FDT_SW_MAGIC` representation into a final `FDT_MAGIC` blob.

## Control Flow
The API is a state machine. After `fdt_create*()`, the blob is in reserve-map mode, where only reserve entries may be added. `fdt_finish_reservemap()` switches to structure mode by pinning the string table at the end of the buffer. Node and property emitters then append tags forward while property names are accumulated backward from the end. `fdt_finish()` appends the final `FDT_END` tag, relocates the string table after the structure block, fixes string offsets inside properties, and rewrites header fields from intermediate state to final values.

## Dependencies
The file depends on low-level pointer helpers from `libfdt_internal.h` plus public constants and endian helpers from the installed headers.

## Integration Points
This is the constructor layer used by `fdt_create_empty_tree()` and any consumer that prefers emitting a DTB sequentially instead of editing a completed blob.

## Risks
The API is state-sensitive; calling functions in the wrong phase yields `-FDT_ERR_BADSTATE`. Name de-duplication is optional and can affect performance or output compactness. Because the string table is temporarily stored at the end of the destination buffer, resizing and finalization logic must be exact to avoid overlap bugs.

## Test/Build Signals
The file is always part of `libfdt`. Creation helpers and empty-tree creation exercise it indirectly, while explicit sequential-write users provide the stronger runtime signal.
