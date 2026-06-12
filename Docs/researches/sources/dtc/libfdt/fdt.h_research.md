# Research: sources/dtc/libfdt/fdt.h

## Purpose
`fdt.h` defines the on-disk flattened device tree layout: header fields, reserve-map entries, node and property records, magic values, tags, and versioned header sizes.

## Important APIs/Data Structures
- `struct fdt_header` describes the binary blob header across format revisions.
- `struct fdt_reserve_entry`, `struct fdt_node_header`, and `struct fdt_property` model the serialized reserve map and structure block records.
- Constants such as `FDT_MAGIC`, `FDT_BEGIN_NODE`, `FDT_PROP`, and `FDT_V17_SIZE` anchor parsing logic throughout the library.

## Control Flow
This header contains no executable control flow. Its main role is to provide a single source of truth for struct shapes and numeric constants consumed by the library and tools.

## Dependencies
The header assumes `fdt16_t`, `fdt32_t`, and `fdt64_t` are already defined by the environment header. It is included by both the public and private sides of `libfdt`.

## Integration Points
Every parser, emitter, and mutator in this subset depends on these definitions. The DTC compiler also uses them when constructing or reading raw blobs in `flattree.c`.

## Risks
Because these structs encode a wire format, even small changes are ABI-breaking. Consumers must also remember that older versions interpret some fields differently or do not define them at all.

## Test/Build Signals
The header is installed by the Meson build and listed among exported include files in both Meson and the makefile fragment. Successful compilation across the library is the immediate signal that its definitions remain consistent.
