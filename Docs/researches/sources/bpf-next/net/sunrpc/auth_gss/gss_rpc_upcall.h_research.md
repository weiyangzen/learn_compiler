# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_upcall.h

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_upcall.h`
- Purpose: declarations for the `gssproxy` RPC upcall client path.
- Important symbols/config:
  - `struct gssp_upcall_data`: bundles input handle/token, returned handle/token/mech OID, optional `svc_cred`, and major/minor GSS status.
  - Prototypes for context accept upcall and per-net client lifecycle.
- Dependencies: GSS API/auth types, generated XDR header, `sunrpc_net`.
- Integration role: shared interface between server-side auth code and `gss_rpc_upcall.c`.
- Risks: ownership is split; callers must use `gssp_free_upcall_data()` to release heap-backed members.
- Study notes: this struct is the ABI surface for the kernel’s `gssproxy` conversation.
