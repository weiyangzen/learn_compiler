# Research: sources/dtc/libfdt/libfdt_internal.h

## Purpose
`libfdt_internal.h` is the private support header for `libfdt`. It centralizes alignment helpers, raw pointer math, lightweight probe macros, private helper declarations, and compile-time assumption controls.

## Important APIs/Data Structures
- Alignment and pointer helpers: `FDT_ALIGN`, `FDT_TAGALIGN`, `fdt_offset_ptr_()`, `fdt_mem_rsv_()`.
- Probe macro `FDT_RO_PROBE()` and private declarations such as `fdt_ro_probe_()`, `fdt_check_node_offset_()`, and `fdt_find_string_len_()`.
- `FDT_SW_MAGIC` defines the temporary magic for sequential-write blobs.
- The `ASSUME_*` enum and `can_assume()` macros gate optional validation removal.

## Control Flow
The main behavioral control is compile-time: callers use `can_assume()` to include or skip runtime checks. This header therefore shapes the defensive behavior of most library C files even though it does not own high-level algorithms itself.

## Dependencies
It includes `fdt.h` and depends on the public environment header being loaded earlier through normal include chains.

## Integration Points
All internal C files in `libfdt` include this header. It is not intended as a public interface, but it is the internal policy layer that ties the library together.

## Risks
The assumption mask is the major risk surface here. Enabling aggressive assumptions can remove important bounds, version, and rollback checks, which is useful for footprint-sensitive trusted environments but dangerous for untrusted input handling.

## Test/Build Signals
This header is compiled transitively by every `libfdt` source file. Different build configurations, especially around `FDT_ASSUME_MASK`, are the meaningful validation dimension.
