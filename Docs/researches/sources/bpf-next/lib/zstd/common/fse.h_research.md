# Research: sources/bpf-next/lib/zstd/common/fse.h

Source group: `group-003990-390d31e642d9`
Grouped report: `Docs/researches/groups/group-003990-390d31e642d9_research.md`

## `sources/bpf-next/lib/zstd/common/fse.h`
- Purpose: public and static-linking API surface for the Finite State Entropy codec used by zstd. It declares version/error helpers, table builders, normalized-count serialization, streaming encode/decode state types, and many inline primitives.
- Important symbols/configuration: `FSE_PUBLIC_API` controls DLL/export visibility; version macros (`FSE_VERSION_*`, `FSE_VERSION_NUMBER`); static allocation macros like `FSE_CTABLE_SIZE_*`, `FSE_DTABLE_SIZE_*`, `FSE_DECOMPRESS_WKSP_SIZE_*`; tuning constants `FSE_MAX_MEMORY_USAGE`, `FSE_MAX_SYMBOL_VALUE`, `FSE_MAX_TABLELOG`, `FSE_MIN_TABLELOG`; `FSE_repeat` models table reuse state.
- Dependencies: `zstd_deps.h` for `size_t`; `bitstream.h` and `mem.h`-style types/functions in static-linking-only mode; inline code relies on `MEM_read16`, `BIT_*`, `assert`, and fixed-width types/macros defined elsewhere.
- Integration role: central contract between FSE encoder/decoder implementations and higher-level zstd/HUF code. `huf.h` explicitly depends on FSE APIs for header/weight compression. Inline encode/decode helpers are performance-critical ABI-like internals shared across TUs.
- Risks: many macros encode layout assumptions and workspace formulas; mis-sized buffers or bad alignment will corrupt tables. Unsafe path `FSE_decodeSymbolFast()` is only valid when no symbol exceeds 50% probability. Reverse-direction stream semantics are easy to misuse when integrating custom bitstreams.
- Study notes: the file is split into a public API area and a `FSE_STATIC_LINKING_ONLY` internal area. The inline structs `FSE_symbolCompressionTransform`, `FSE_DTableHeader`, and `FSE_decode_t` explain the exact CTable/DTable memory layout used by the `.c` files.
