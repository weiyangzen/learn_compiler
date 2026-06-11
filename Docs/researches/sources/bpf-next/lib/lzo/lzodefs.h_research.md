# Research: sources/bpf-next/lib/lzo/lzodefs.h

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lzo/lzodefs.h`
Purpose: shared LZO kernel header defining copy primitives, architecture feature toggles, and LZO1X format constants.

Important symbols/configuration:
- `LZO_VERSION` distinguishes original format (`0`) from RLE-capable format (`1`).
- Copy helpers: `COPY4`, `COPY8`, with 64-bit fast path on `CONFIG_X86_64`/`CONFIG_ARM64`.
- Arch feature macros: `LZO_USE_CTZ64`, `LZO_USE_CTZ32`, `LZO_FAST_64BIT_MEMORY_ACCESS`.
- Format constants: marker classes `M1..M4`, min/max lengths and offsets, `MIN_ZERO_RUN_LENGTH`, `MAX_ZERO_RUN_LENGTH`.
- Dictionary configuration: `lzo_dict_t`, `D_BITS`, `D_SIZE`, `D_MASK`.

Dependencies:
- Assumes kernel config/endian macros and unaligned access helpers from including C files.

Integration role:
- Central contract between compressor and decompressor for opcode encoding, zero-run extension, and architecture-specific fast paths.

Risks:
- Offset/marker constants are wire-format-defining; changing them would break compatibility.
- Architecture macros alter emitted code paths and match-length scan strategy, so portability bugs can hide behind config differences.

Study notes:
- This header is the map for interpreting LZO opcodes in both encoder and decoder.
- The version/RLE constants explain the ambiguous-copy avoidance logic seen in the compressor and the zero-run decode path in the decompressor.
