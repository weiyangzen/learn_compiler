# Research: sources/dtc/libfdt/fdt_check.c

## Purpose
`fdt_check.c` performs full structural validation of a flattened device tree beyond the header checks done in `fdt.c`.

## Important APIs/Data Structures
- `fdt_check_full()` is the only exported routine in this file.
- It uses `fdt_next_tag()`, `fdt_get_name()`, `fdt_getprop_by_offset()`, and reserve-map enumeration helpers to validate the structure block and root-node shape.

## Control Flow
`fdt_check_full()` first verifies the caller-provided buffer size, then runs `fdt_check_header()`, then confirms the reported totalsize fits within the buffer. It validates that the reserve map terminates properly, then walks the structure block tag by tag, tracking node depth and ensuring the root node is unique and unnamed. Property tags are verified by resolving their metadata through the public property API.

## Dependencies
The file depends entirely on other `libfdt` layers: low-level header and traversal routines, reserve-map APIs, and read-only property accessors.

## Integration Points
This function is the strongest built-in blob validator in the library and is the natural API for callers that need stricter assurance before trusting a blob.

## Risks
The check is structural, not semantic; it does not validate schema-level meaning or all cross-reference correctness. The routine also assumes the public helper APIs used during validation are themselves correct, so bugs in lower layers can weaken its guarantees.

## Test/Build Signals
This file is compiled into `libfdt` by default. Any consumer performing explicit blob validation before mutation or parsing is exercising this path.
