# Research: sources/bpf-next/include/linux/sunrpc/xdr.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/xdr.h`
Purpose: central XDR buffer, stream, and encode/decode API for SUNRPC. Important symbols/config: `XDR_UNIT`, `XDR_QUADLEN`, `struct xdr_netobj`, `struct xdr_buf`, `struct xdr_stream`, pre-encoded RPC constants (`rpc_success`, `rpc_auth_null`, etc.), stream reservation helpers, page-based encode/decode APIs, and a large set of inline primitive encoders/decoders. Dependencies/integration: foundational for both client and server RPC, bridging wire layout, page-backed buffers, scatterlists, and protocol constants. Risks/study notes: buffer/page bookkeeping is subtle, especially head/page/tail and scratch-buffer commit paths; many functions return `NULL`, `-EBADMSG`, or `-EMSGSIZE` and must be checked rigorously; this header is effectively a core ABI for all generated and handwritten XDR code.
