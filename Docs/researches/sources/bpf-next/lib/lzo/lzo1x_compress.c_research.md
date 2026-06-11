# Research: sources/bpf-next/lib/lzo/lzo1x_compress.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lzo/lzo1x_compress.c`
Purpose: kernel LZO1X compressor implementation, with both legacy and RLE-capable bitstream support generated through macros.

Important symbols/configuration:
- Macro scheme switches between unsafe and safe variants: `LZO_SAFE(name)`, `HAVE_OP`, `NEED_OP`, `LZO_UNSAFE`.
- Core worker: `lzo1x_1_do_compress()` scans for matches using a dictionary hash table in caller-provided `wrkmem`.
- Wrapper: `lzogeneric1x_1_compress()` chunks input, resets dictionary per chunk, emits version header (`17`, then `bitstream_version`) for versioned streams, and writes end marker.
- Exported APIs: `lzo1x_1_compress()` for v0, `lzorle1x_1_compress()` for RLE-enabled v1.

Dependencies:
- Uses `linux/lzo.h` constants/error codes and `lzodefs.h` match markers, offset limits, copy helpers, and `LZO_VERSION`.
- Uses unaligned access heavily for hash and match probing.

Integration role:
- Main LZO encoder used by kernel callers; source is designed to be reused verbatim by the safe wrapper translation unit.

Risks:
- Heavy macro indirection makes control flow and symbol names easy to misread.
- RLE zero-run special handling is only active when `bitstream_version` is nonzero; compatibility depends on matching decoder behavior.
- Unsafe variant assumes output buffer sufficiency via `HAVE_OP(x) == 1`.

Study notes:
- First understand the literal/match opcode emission cases (`M2`, `M3`, `M4`) from `lzodefs.h`, then trace how this file chooses among them by `m_len` and `m_off`.
- The chunking loop bounds work to `m4_max_offset + 1`, resetting the dictionary each chunk.
