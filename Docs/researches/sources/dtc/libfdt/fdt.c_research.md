# Research: sources/dtc/libfdt/fdt.c

## Purpose
`fdt.c` provides the lowest-level blob validation, tag walking, offset checking, string-table search, and raw relocation helpers that the rest of `libfdt` builds on.

## Important APIs/Data Structures
- `fdt_ro_probe_()` performs minimal read-only sanity checks and returns totalsize on success.
- `fdt_check_header()` validates the header and block bounds for complete blobs.
- `fdt_offset_ptr()` and `fdt_next_tag()` are the core safe-pointer and tag-advance primitives.
- `fdt_next_node()`, `fdt_first_subnode()`, and `fdt_next_subnode()` implement tree traversal over raw structure tags.
- `fdt_move()` relocates a full blob into another buffer.

## Control Flow
Most entry points begin by honoring `FDT_ASSUME_MASK` shortcuts, then fall back to explicit alignment, version, and bounds checks. Traversal is tag driven: `fdt_next_tag()` reads the current structure token, skips over the token-specific payload, and returns the aligned next offset. Higher-level walkers loop on this primitive and adjust depth counters to find nodes and subnodes.

## Dependencies
The file includes the public `fdt.h` / `libfdt.h` interfaces and private helpers from `libfdt_internal.h`. It relies on byte-order helpers from `libfdt_env.h`.

## Integration Points
Every other C file in `libfdt` depends on these routines either directly or through macros such as `FDT_RO_PROBE`. This file is effectively the foundation for all read-only, read-write, sequential-write, and overlay operations.

## Risks
The assumption-mask system can compile out large portions of validation, trading safety for code size. Tag parsing is inherently brittle because it must handle old layout variants, alignment rules, and truncated input safely. Any mistake here propagates to the entire library.

## Test/Build Signals
`sources/dtc/libfdt/meson.build` always includes this file in the library. Since it underpins all other functionality, broad library test coverage is the practical signal rather than any file-local tests.
