# Research: sources/bpf-next/lib/842/842_compress.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/842/842_compress.c`
- Purpose: software encoder for the kernel’s 842 compression format, exported as `sw842_compress()`. It packs template opcodes, literal/index payloads, an `END` marker, then a big-endian CRC32, and pads the stream to 8-byte alignment.
- Important symbols: `comp_ops` is the core template table mapping 8-byte input layouts to opcode IDs and parameter widths; `struct sw842_param` carries rolling input/output state plus 2/4/8-byte match caches and fixed-size hash tables; `add_bits()` is the bitstream writer with split-write handling near buffer boundaries; `process_next()` chooses the first matching template, falling back to the last template entry.
- Match/indexing design: per-width hash tables (`htable8/4/2`) track previously seen chunks via ring-style replacement in `update_hashtables()`. `check_template()` lazily resolves needed indices through `check_index()`/`find_index()`, so only the referenced widths are hashed per candidate template.
- Configuration/dependencies: depends on `842.h` for opcode constants/bit widths and on `842_debugfs.h` for optional template counters. Module parameter `strict` (`sw842_strict`) rejects non-8-byte input so output stays compatible with hardware decompressors that do not understand `OP_SHORT_DATA`.
- Integration role: built as `842_compress.o` when `CONFIG_842_COMPRESS` is enabled; exported GPL symbol suggests reuse by other kernel subsystems, not just local callers.
- Risks/study notes: hash nodes are statically sized from `I*_BITS`, so the workspace buffer size contract (`SW842_MEM_COMPRESS`) is critical. `repeat_count` handling is subtle because repeat encoding is 0-based and capped by `REPEAT_BITS_MAX`. Short trailing bytes are encoded only through `add_short_data_template()`, so interoperability depends on whether peer decoders support that template.
