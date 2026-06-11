# Research: sources/binutils-gdb/zlib/deflate.h

Source group: `group-000671-fd87fca09634`
Grouped report: `Docs/researches/groups/group-000671-fd87fca09634_research.md`

## `sources/binutils-gdb/zlib/deflate.h`
- Purpose: private header defining the compressor’s internal state, constants, tree metadata, and performance-critical tally macros; it is explicitly not part of the public application ABI.
- Important symbols/configuration: stream status constants (`INIT_STATE` through `FINISH_STATE`), Huffman constants (`L_CODES`, `D_CODES`, `BL_CODES`, `MAX_BITS`), buffer constants (`Buf_size`, `MIN_LOOKAHEAD`, `WIN_INIT`), and compile-time switches `GZIP`/`LIT_MEM`.
- Core type: `deflate_state` holds stream linkage, wrapper state, sliding window/hash chains, match search tuning, Huffman tree work buffers, pending output buffers, bit accumulator state, and memory-sanitizer support state via `high_water`.
- ABI-relevant helpers: `put_byte`, `d_code`, `_tr_tally_lit`, and `_tr_tally_dist` are inline-like macros that directly mutate `deflate_state`; tree entry layout is `ct_data`, with `Freq`/`Code` and `Dad`/`Len` aliases.
- Dependencies: includes `zutil.h`; declares tree functions implemented elsewhere (`_tr_init`, `_tr_flush_block`, `_tr_flush_bits`, `_tr_align`, `_tr_stored_block`) and external tables `_length_code[]` / `_dist_code[]`.
- Integration role: shared contract between `deflate.c` and tree-building code; its field layout explains why `deflate.c` can overlay symbol storage on `pending_buf` and why many routines use macros instead of function calls.
- Risks: many invariants are only documented in comments, not encoded in types; layout-sensitive fields and macros assume exact buffer relationships; compile-time feature toggles materially change memory layout and behavior.
- Study notes: read this alongside `deflate.c`; map `deflate_state` fields to the places they are initialized in `deflateInit2_()`, reset in `lm_init()`, and consumed in `_tr_tally_*` and `longest_match()`.
