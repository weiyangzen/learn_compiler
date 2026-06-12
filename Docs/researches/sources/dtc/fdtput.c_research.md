# Research: sources/dtc/fdtput.c

## Purpose
`fdtput` is the mutable DTB utility in the DTC toolset. It can write properties, create nodes, delete nodes, and delete properties in an existing flattened device tree blob.

## Important APIs/Data Structures
- `enum oper_type` selects write, create, remove-node, or delete-property behavior.
- `struct display_info` carries operation, value type/size, verbosity, and auto-path behavior across helpers.
- `encode_value()` translates command-line tokens into the binary property payload expected by `fdt_setprop()`.
- `create_paths()`, `create_node()`, `delete_prop()`, and `delete_node()` are thin wrappers around `libfdt` mutation APIs.

## Control Flow
`main()` parses operation flags and optional value typing, reads the target filename, validates the remaining positional arguments, and calls `do_fdtput()`. `do_fdtput()` reads the blob once, dispatches on `disp->oper`, optionally auto-creates missing path components, performs the mutation, then packs and writes the blob back. For property writes, the value path is `encode_value()` then `store_key_value()`, with `realloc_property()` used to retry on `-FDT_ERR_NOSPACE`.

## Dependencies
The file depends on `libfdt` for all structural edits and queries, and on `util.h` for file I/O, typed option decoding, allocation wrappers, and shared usage handling. Its sizing logic uses FDT header and property structs from `libfdt`.

## Integration Points
`sources/dtc/meson.build` builds this file into the installed `fdtput` executable. It is the primary CLI consumer of the read-write and in-place mutation APIs implemented in `sources/dtc/libfdt/fdt_rw.c` and `sources/dtc/libfdt/fdt_wip.c`.

## Risks
The property encoder accepts multiple numeric modes, but its storage path only emits 4-byte cells or single bytes; a requested `size == 2` still falls through the single-byte write path, which is a correctness risk for 16-bit values. The tool also rewrites the original file in place after mutation, so any failure after reading but before writing leaves the original on disk unchanged but offers no transactional backup.

## Test/Build Signals
This file is compiled as part of the normal tools build when `-Dtools=true`. There are no dedicated tests in the file, so practical confidence comes from successful compilation and the wider DTC/libfdt test matrix.
