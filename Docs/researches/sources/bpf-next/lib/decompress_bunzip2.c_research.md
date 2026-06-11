# Research: sources/bpf-next/lib/decompress_bunzip2.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_bunzip2.c`
- Purpose: in-kernel bzip2 decompressor adapted from small-footprint userspace code.
- Important symbols: `struct bunzip_data`, Huffman `group_data`, status codes (`RETVAL_*`), and pipeline functions `get_bits`, `get_next_block`, `read_bunzip`, `start_bunzip`, `bunzip2`.
- Dependencies/configuration: uses `<linux/decompress/mm.h>` allocators and `CRC32_POLY_BE`; `STATIC/PREBOOT` changes whether it exposes `bunzip2()` or `__decompress()`.
- Integration role: parses bzip2 block headers, builds per-group Huffman tables, decodes MTF/run-length streams into `dbuf`, inverts Burrows-Wheeler, validates per-block and file CRCs, and supports either direct buffer output or callback flushing.
- Risks/study notes: this is stateful and streaming-capable but memory-heavy due to large intermediate buffers and selector tables; many integrity failures converge to generic negative return codes, so callers mostly get success/fail semantics.
