# Research: sources/dtc/libfdt/fdt_rw.c

## Purpose
`fdt_rw.c` implements the full read-write mutation layer for complete DTBs: adding/removing reserve entries, properties, and nodes; changing names and property values; repacking; and converting old or badly laid out blobs into writable form.

## Important APIs/Data Structures
- Probe and layout helpers: `fdt_rw_probe_()`, `fdt_blocks_misordered_()`, `fdt_open_into()`, `fdt_pack()`.
- Internal splicing primitives: `fdt_splice_()`, `fdt_splice_mem_rsv_()`, `fdt_splice_struct_()`, `fdt_splice_string_()`.
- Mutation APIs: `fdt_setprop_namelen()`, `fdt_appendprop()`, `fdt_delprop()`, `fdt_add_subnode*()`, `fdt_del_node()`, `fdt_set_name()`, `fdt_add_mem_rsv()`, `fdt_del_mem_rsv()`.
- String-table management: `fdt_find_add_string_()` with optional rollback behavior.

## Control Flow
All public mutators first ensure the blob is writable: correct version, sane block order, and acceptable layout. Structural edits are implemented by memmoving tail regions and adjusting header offsets and sizes. Property creation first ensures the property name exists in the string table, then splices space into the structure block, then fills the new metadata and payload. `fdt_open_into()` is the major conversion routine, optionally reordering misordered blocks and upgrading to version 17 layout.

## Dependencies
This file depends on both read-only APIs and low-level helpers from `fdt.c`, plus the private assumption-mask and pointer helpers in `libfdt_internal.h`.

## Integration Points
This is the main mutation backend for `fdtput`, overlay merge logic, and any consumer editing a fully formed blob in memory. It also bridges older blobs into the canonical writable layout used by the rest of the library.

## Risks
The splicing model is efficient but delicate because every successful memmove must be matched by correct header updates. Assumption flags can intentionally skip rollback, leaving the string table in a suboptimal but valid intermediate state after some failures. Buffer-size and block-order mistakes surface as `-FDT_ERR_NOSPACE` or `-FDT_ERR_BADLAYOUT`, so callers must size destination buffers carefully.

## Test/Build Signals
The file is always part of `libfdt`. Successful use by `fdtput` and overlay application provides strong integration coverage, since both rely heavily on these mutators.
