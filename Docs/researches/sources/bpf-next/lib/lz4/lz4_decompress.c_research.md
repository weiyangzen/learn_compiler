# Research: sources/bpf-next/lib/lz4/lz4_decompress.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lz4/lz4_decompress.c`
Purpose: kernel-adapted LZ4 decoder covering safe, partial, fast, dictionary-based, and streaming decompression.

Important symbols/configuration:
- `LZ4_decompress_generic()` is the single inlined engine parameterized by end condition (`endOnInputSize` vs `endOnOutputSize`), partial/full decode, and dictionary mode.
- Public entry points include `LZ4_decompress_safe`, `LZ4_decompress_safe_partial`, `LZ4_decompress_fast`, `LZ4_decompress_*_continue`, and `*_usingDict`.
- Shortcut tables `inc32table` and `dec64table` optimize short-offset overlapping copies.
- Error convention: failures return a negative value derived from bytes consumed from input.

Dependencies:
- Uses `lz4defs.h` for token constants, copy helpers, `LZ4_STATIC_ASSERT`, and dictionary enums.
- Uses kernel headers for module export and unaligned access.

Integration role:
- Decodes blocks produced by both single-shot and streaming LZ4 encoders, including prefix and external-dictionary cases needed for rolling buffers.

Risks:
- `LZ4_decompress_fast()` trusts `originalSize` and does not validate input length; misuse is dangerous compared with the safe variants.
- The generic loop has many branch-dependent invariants around `LASTLITERALS`, wild copies, and ext-dict stitching; small edits can break parser restrictions.
- Streaming state (`prefixEnd`, `prefixSize`, `externalDict`) must match actual buffer layout.

Study notes:
- Separate the logic into phases: decode literal length, copy literals, read offset, decode match length, then resolve either prefix/ext-dict or in-block match copy.
- The “double dictionary” helpers are specifically for wrapped/ring-buffer streaming decode.
