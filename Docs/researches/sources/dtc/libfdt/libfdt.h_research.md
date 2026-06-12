# Research: sources/dtc/libfdt/libfdt.h

## Purpose
`libfdt.h` is the primary public header for `libfdt`. It exposes error codes, version bounds, byte-access helpers, traversal APIs, mutation APIs, overlay APIs, and a large amount of inline documentation for consumers.

## Important APIs/Data Structures
- Error/status contract: `FDT_ERR_*`, `FDT_MAX_PHANDLE`, and supported-version constants.
- Inline endian-safe accessors: `fdt16_ld()`, `fdt32_ld()`, `fdt32_st()`, `fdt64_ld()`, `fdt64_st()`.
- Traversal/search APIs such as `fdt_next_node()`, `fdt_first_subnode()`, and convenience iteration macros.
- Full public mutation and overlay API declarations, including the sequential-write, read-write, and in-place layers.

## Control Flow
As a header, it mostly defines interfaces and inline helpers rather than owning a runtime control path. Its documentation does encode expected calling patterns, especially for traversal and mutation helpers.

## Dependencies
It includes `libfdt_env.h` for portable integer types and `fdt.h` for wire-format structs and constants.

## Integration Points
This header is the public contract consumed by the DTC utilities, the Python bindings, and external projects linking against `libfdt`. It is also installed and exported via pkg-config by the Meson build.

## Risks
Because it is the public API surface, backward compatibility matters. The header is large and macro-heavy, so changes can affect both C callers and SWIG-generated bindings. The inline helpers also need to remain safe on architectures with strict alignment requirements.

## Test/Build Signals
The Meson build installs this header and exposes `libfdt` as an overridable dependency. Successful compilation of the tools, bindings, and downstream users is the main integration signal.
