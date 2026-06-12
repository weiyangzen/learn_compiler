# Research: sources/dtc/libfdt/fdt_empty_tree.c

## Purpose
`fdt_empty_tree.c` provides a convenience API for creating a minimal, valid, openable device tree containing only the root node.

## Important APIs/Data Structures
- `fdt_create_empty_tree()` is the sole function.
- It composes the sequential-write APIs: `fdt_create()`, `fdt_finish_reservemap()`, `fdt_begin_node()`, `fdt_end_node()`, `fdt_finish()`, and finally `fdt_open_into()`.

## Control Flow
The function is linear. It creates an empty sequential-write blob, finalizes the reserve map, emits the root node begin/end tags, finishes the blob, then reopens it into read-write layout so normal mutation APIs can operate on it.

## Dependencies
It depends on the sequential-write implementation in `fdt_sw.c` and the read-write conversion path in `fdt_rw.c`.

## Integration Points
This is a starter API for callers that want a blank DTB buffer without hand-assembling the minimum legal structure.

## Risks
The function assumes the caller supplied a sufficiently large buffer and propagates `-FDT_ERR_NOSPACE` otherwise. It also bakes in the canonical creation sequence; any future change to the minimal valid blob shape would need to be reflected here.

## Test/Build Signals
The file is a standard `libfdt` compilation unit. Confidence comes from higher-level tests that create new trees and then mutate them with the read-write APIs.
