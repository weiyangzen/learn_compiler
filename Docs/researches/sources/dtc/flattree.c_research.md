# Research: sources/dtc/flattree.c

## Purpose
`flattree.c` is the conversion bridge between DTC's in-memory tree representation and the flattened device tree binary or assembly formats. It handles both serialization (`dt_to_blob()`, `dt_to_asm()`) and deserialization (`dt_from_blob()`).

## Important APIs/Data Structures
- `version_table[]` captures supported DTB format revisions and the feature flags each revision exposes.
- `struct emitter` abstracts output backends so the same tree walk can emit binary data or assembler directives.
- `flatten_tree()` serializes a `struct node` hierarchy into structure and string blocks.
- `struct inbuf` plus `flat_read_*()` helpers implement bounded parsing of incoming blob sections.
- `unflatten_tree()` reconstructs live `struct node` / `struct property` objects from structure tags.

## Control Flow
For writes, `dt_to_blob()` chooses a `version_info`, flattens the tree, appends `FDT_END`, constructs the reserve map, synthesizes an `fdt_header`, applies user-requested padding/alignment, and writes the assembled blob. `dt_to_asm()` follows the same logical structure but emits labels and `.byte` directives instead of a packed binary buffer. For reads, `dt_from_blob()` reads the header, validates size/version fields enough to locate blocks, initializes bounded input windows for the reserve map, structure block, and string table, then uses `unflatten_tree()` to rebuild the live tree recursively.

## Dependencies
This file depends heavily on DTC internals from `dtc.h`, `srcpos.h`, and the data-buffer helpers used across the compiler. It also relies on the public FDT structs and constants from `libfdt` headers for on-disk layout knowledge.

## Integration Points
`sources/dtc/meson.build` compiles this file into the main `dtc` executable. Its read path feeds the same `struct dt_info` model manipulated by `sources/dtc/livetree.c`, while its write path is the final binary/assembly emission stage for compiled trees.

## Risks
This file contains a large amount of version-specific behavior: full-path node naming in older revisions, variable alignment rules, explicit NOP handling, and hand-built header offsets. The parser dies on malformed or truncated blobs rather than trying to recover, which is appropriate for a compiler but means error handling is intentionally fatal. The binary and assembly emitters must stay behaviorally aligned or the two output modes can drift.

## Test/Build Signals
The strongest build signal is that this file is a core source of the `dtc` compiler. It is compiled whenever tools are enabled, and any regression typically surfaces through general compile/decompile tests rather than file-local unit tests.
