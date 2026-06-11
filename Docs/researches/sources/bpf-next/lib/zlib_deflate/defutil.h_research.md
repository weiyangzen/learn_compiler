# Research: sources/bpf-next/lib/zlib_deflate/defutil.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_deflate/defutil.h`
- Shared internal header for deflate tree and LZ77 code: defines `deflate_state`, Huffman node types, buffer sizing macros, bit-buffer helpers, pending-output flushing, and cross-file function prototypes.
- Important configuration is the memory model (`zlib_deflate_*_memsize()`), stream states (`INIT_STATE`, `BUSY_STATE`, `FINISH_STATE`), bit I/O macros (`send_bits`, `put_short`, `flush_pending`), and optional DFLTCC-aligned workspace sizing.
- Main risk is that many correctness-critical invariants are encoded as macros and layout assumptions rather than runtime checks; this file is the best starting point for understanding state ownership across `deflate.c` and `deftree.c`.
