# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.c

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.c`
- Purpose: kernel-side XDR encoder/decoder for the GSS proxy upcall path, mainly `accept_sec_context` request/response marshalling.
- Important symbols: low-level helpers `gssx_enc_bool`, `gssx_dec_buffer`, `gssx_enc_name`, `gssx_dec_ctx`; top-level entry points `gssx_enc_accept_sec_context` and `gssx_dec_accept_sec_context`.
- Dependencies: SUNRPC XDR stream helpers (`xdr_reserve_space`, `xdr_inline_decode`, `xdr_write_pages`, `xdr_inline_pages`), kernel allocators, `svc_cred`/group handling, and constants from `gss_rpc_xdr.h`.
- Integration role: bridges kernel RPCSEC_GSS server code to userspace gss-proxy by converting kernel structs into the on-wire GSSX/XDR representation and back, including page-backed input/output tokens.
- Risks: several “dummy consume” decoders ignore nested return codes (`dummy_dec_opt_array`, `dummy_dec_nameattr_array`); `gssx_enc_call_ctx` writes `*p` without checking `xdr_reserve_space` for NULL; first option encode error there can be overwritten by the second; memory ownership is asymmetric and tightly coupled to callers.
- Study notes: this code intentionally supports only a narrow subset of the protocol. Many fields are encoded/decoded as empty placeholders, and only the `linux_creds_v1` option is interpreted from option arrays.
