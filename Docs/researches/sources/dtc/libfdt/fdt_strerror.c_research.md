# Research: sources/dtc/libfdt/fdt_strerror.c

## Purpose
`fdt_strerror.c` maps `libfdt` status codes to stable human-readable strings.

## Important APIs/Data Structures
- `struct fdt_errtabent` holds a single string entry.
- `fdt_errtable[]` is the static lookup table keyed by negative error-code magnitude.
- `fdt_strerror()` is the only exported function.

## Control Flow
`fdt_strerror()` special-cases positive values as valid offsets/lengths and zero as success, then looks up negative codes in `fdt_errtable[]`. Missing entries fall back to `"<unknown error>"`.

## Dependencies
The file depends on the public error-code constants defined in `libfdt.h`.

## Integration Points
This helper is used throughout the tools layer, especially by command-line utilities that need user-facing diagnostics for `libfdt` failures.

## Risks
The mapping is only as complete as the static table. Adding a new public error code without updating this file degrades diagnostics to the generic unknown-error string.

## Test/Build Signals
The file is compiled into `libfdt` by every supported build path. Its behavior is simple enough that compile-time coverage and incidental runtime use are usually sufficient.
