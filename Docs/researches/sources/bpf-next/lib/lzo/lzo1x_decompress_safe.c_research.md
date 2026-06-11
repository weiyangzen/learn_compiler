# Research: sources/bpf-next/lib/lzo/lzo1x_decompress_safe.c

Source group: `group-003977-460d8d4e1807`
Grouped report: `Docs/researches/groups/group-003977-460d8d4e1807_research.md`

## `sources/bpf-next/lib/lzo/lzo1x_decompress_safe.c`
Purpose: bounds-checked LZO1X decoder for the kernel, including support for the newer RLE/zero-run bitstream extension.

Important symbols/configuration:
- Guard macros: `HAVE_IP`, `HAVE_OP`, `NEED_IP`, `NEED_OP`, `TEST_LB`.
- `MAX_255_COUNT` prevents integer overflow while decoding extended length fields with repeated zero bytes.
- Main API: `lzo1x_decompress_safe()`, returning `LZO_E_*` status codes and updating `*out_len`.
- Detects versioned streams with leading `17` + version byte, then supports a zero-run opcode path when `bitstream_version` is set.

Dependencies:
- Uses `linux/lzo.h` for error codes and public API contracts, `lzodefs.h` for opcode constants and copy helpers.
- Conditional `EXPORT_SYMBOL_GPL`/module metadata when not built `STATIC`.

Integration role:
- Sole decompressor object in the Makefile; handles both classic and RLE-enabled streams safely.

Risks:
- Decoder correctness relies on precise state transitions (`state`, `next`) and lookbehind validation.
- Several length-extension loops must avoid overflow and input overrun; this file explicitly hardens those cases.
- The end-of-stream condition is encoded as a special match (`m_pos == op` after `M4` path), which is format-specific and non-obvious.

Study notes:
- Read it as a bytecode interpreter: opcode class from `t`, then derive match distance/length, perform copy, and optionally append trailing literals via `match_next`.
- The RLE zero-run path is embedded in the `t < 32`/`M4` branch rather than being a separate top-level mode.
