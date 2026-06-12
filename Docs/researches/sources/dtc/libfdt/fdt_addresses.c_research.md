# Research: sources/dtc/libfdt/fdt_addresses.c

## Purpose
This file implements helpers around `#address-cells` and `#size-cells`, plus a convenience function for appending address/size range properties in the binary cell format expected by device trees.

## Important APIs/Data Structures
- `fdt_address_cells()` and `fdt_size_cells()` read the canonical cell-count properties, applying DT defaults when absent.
- Internal `fdt_cells()` validates that the property is exactly one cell and does not exceed `FDT_MAX_NCELLS`.
- `fdt_appendprop_addrrange()` encodes a `(addr, size)` pair according to the parent node's cell counts and appends it to a target property.

## Control Flow
The helper path is straightforward: read the count property, validate length and range, then branch on one-cell vs two-cell encodings when serializing `addr` and `size`. The append helper returns structural or semantic `libfdt` errors on malformed inputs.

## Dependencies
The file depends on the read-only property APIs from `libfdt` and on byte-order helpers for explicit 32-bit and 64-bit cell storage.

## Integration Points
This is a focused utility layer inside `libfdt`, used by callers that want to generate bus address or register-style properties without manually encoding cells.

## Risks
`fdt_appendprop_addrrange()` only supports one or two cells for both address and size. Trees using wider encodings are rejected even if the raw property would be representable. The helper also enforces overflow checks for one-cell addresses and sizes, which is correct but easy for callers to trip.

## Test/Build Signals
The file is always part of `libfdt` in both Meson and make-based source lists. Its correctness is usually exercised indirectly through callers that manipulate register and range properties.
