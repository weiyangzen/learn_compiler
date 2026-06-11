# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.h

Source group: `group-004144-8ba6f66d7a7f`
Grouped report: `Docs/researches/groups/group-004144-8ba6f66d7a7f_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_xdr.h`
- Purpose: local protocol description for the kernel’s limited GSSX RPC/XDR implementation.
- Important symbols/config: string constants `LUCID_OPTION`, `LUCID_VALUE`, `CREDS_OPTION`, `CREDS_VALUE`; struct families `gssx_status`, `gssx_ctx`, `gssx_cred`, `gssx_arg_accept_sec_context`, `gssx_res_accept_sec_context`; many unimplemented call hooks are defined as `NULL`.
- Dependencies: SUNRPC core headers for XDR, client, and socket transport types.
- Integration role: shared ABI contract between the XDR codec and the GSS proxy upcall logic; size macros such as `GSSX_ARG_accept_sec_context_sz` and `GSSX_RES_accept_sec_context_sz` appear intended for request/reply buffer sizing.
- Risks: many size constants are explicitly “somewhat arbitrary”; if protocol fields or max token sizes evolve, these macros can drift from reality; unsupported RPCs are compile-time stubbed rather than partially implemented.
- Study notes: this header models only the pieces the kernel consumes today, not the full GSSX protocol surface.
