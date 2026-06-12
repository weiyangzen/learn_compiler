# Research: sources/dtc/libfdt/fdt_ro.c

## Purpose
`fdt_ro.c` provides the public read-only query layer for flattened device trees: node lookup, property lookup, string-table access, path reconstruction, phandle search, compatible matching, and string-list helpers.

## Important APIs/Data Structures
- String and property accessors: `fdt_get_string()`, `fdt_get_name()`, `fdt_getprop()`, `fdt_get_property*()`.
- Tree navigation: `fdt_subnode_offset*()`, `fdt_path_offset*()`, `fdt_parent_offset()`, `fdt_node_depth()`, `fdt_get_path()`.
- Search helpers: `fdt_node_offset_by_phandle()`, `fdt_node_offset_by_prop_value()`, `fdt_node_offset_by_compatible()`.
- String-list utilities: `fdt_stringlist_count()`, `fdt_stringlist_search()`, `fdt_stringlist_get()`.
- Phandle helpers: `fdt_find_max_phandle()` and `fdt_generate_phandle()`.

## Control Flow
Most functions begin with `FDT_RO_PROBE()` and then perform linear scans over the structure block. Node and property lookups use `fdt_next_node()` and `fdt_next_property_offset()` rather than indexes, so the library walks the serialized structure each time. Several routines contain special handling for pre-v16 alignment and older full-path naming rules.

## Dependencies
This file depends on the low-level primitives in `fdt.c`, public constants from `fdt.h`, and private helpers from `libfdt_internal.h`.

## Integration Points
It is the main read API surface exposed by `libfdt.h`, and nearly every other library layer depends on it. Overlay handling, read-write mutation, and in-place updates all call into this file for lookups.

## Risks
Many searches are explicitly documented in comments as linear and potentially inefficient. The compatibility code for older blob versions and realignment rules adds subtlety. Because most APIs operate over raw serialized data, malformed inputs can only be handled safely if lower-level validation remains correct.

## Test/Build Signals
This file is a core `libfdt` source and is always built. Its exported API surface is broad, so regressions typically show up quickly in the larger `libfdt` and DTC test suites.
