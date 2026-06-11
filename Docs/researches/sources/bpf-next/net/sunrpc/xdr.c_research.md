# Research: sources/bpf-next/net/sunrpc/xdr.c

Source group: `group-004146-af056b63ab32`
Grouped report: `Docs/researches/groups/group-004146-af056b63ab32_research.md`

## `sources/bpf-next/net/sunrpc/xdr.c`
Purpose: core XDR buffer/stream implementation for SUNRPC: encoding, decoding, page-backed buffer manipulation, subsegment extraction, and scatter/gather conversion.

Important symbols/configuration:
- Encoding helpers: `xdr_encode_netobj`, `xdr_encode_opaque[_fixed]`, `xdr_encode_string`, `xdr_write_pages`.
- Buffer plumbing: `xdr_buf_to_bvec`, `xdr_inline_pages`, `xdr_buf_subsegment`, `xdr_process_buf`, `xdr_buf_trim`.
- Stream lifecycle: `xdr_init_encode`, `xdr_reserve_space`, `xdr_reserve_space_vec`, `xdr_truncate_encode`; `xdr_init_decode`, `xdr_inline_decode`, `xdr_finish_decode`.
- Buffer surgery: `xdr_shrink_bufhead`, `xdr_shrink_pagelen`, `xdr_stream_move_subsegment`, `xdr_stream_zero`.
- Page copy/shift internals: `_copy_to_pages`, `_copy_from_pages`, `_shift_data_left_pages`, `_shift_data_right_pages`.
- Array/auth helpers: `xdr_decode_array2`, `xdr_encode_array2`, `xdr_stream_decode_opaque_auth`, `xdr_stream_encode_opaque_auth`.

Dependencies/integration role:
- Shared substrate for client and server transports, including zero-copy/page-based paths.
- Converts `xdr_buf` layouts into `bio_vec` for socket send paths and into scatterlists for crypto/checksum-like actors.
- Emits tracepoints on overflow/alignment issues.

Risks:
- This file is highly stateful; correctness depends on synchronized updates of `buf->len`, `buf->buflen`, `head/page/tail` lengths, and stream cursor state.
- Cross-page encode/decode uses scratch buffers and transient pointer validity; misuse by callers can corrupt encoded streams.
- Sparse-page fill path (`XDRBUF_SPARSE_PAGES`) is non-obvious and worth validating separately.

Study notes:
- Start with `struct xdr_buf` mental model: head kvec + pages + tail kvec.
- Then trace two flows:
- Encode path: `xdr_init_encode` -> `xdr_reserve_space` / `xdr_write_pages`.
- Decode path: `xdr_init_decode` -> `xdr_inline_decode` / `xdr_read_pages`.
- The shift helpers explain how alignment and page/tail reshaping works.
