# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_upcall.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_rpc_upcall.c`
- Purpose: client-side RPC transport to `gssproxy` over a Unix-domain socket for server-side GSS accept-context upcalls.
- Important symbols/config:
  - `GSSPROXY_SOCK_PATHNAME`, program/version constants, and `gssp_procedures[]` RPC procedure table.
  - `gssp_rpc_create()`: creates an AF_LOCAL `rpc_clnt` with no idle reconnects.
  - `set_gssp_clnt()/clear_gssp_clnt()/get_gssp_clnt()`: per-net cached client management.
  - `gssp_accept_sec_context_upcall()`: marshals an accept-context RPC, extracts returned mech/context/credentials, and normalizes principals.
- Dependencies: `sunrpc_net`, local RPC transport, generated XDR encode/decode helpers from `gss_rpc_xdr.h`, svc credential structures.
- Integration role: this is the kernel-to-`gssproxy` path used when kernel server code needs user-space GSS assistance.
- Risks:
  - Error remapping intentionally turns transport failures like `ECONNREFUSED` into retryable `-EAGAIN`.
  - Receive-page allocation is manual and tied to max group-list sizing.
  - Principal canonicalization (`service/host@REALM` -> `service@host`) is lossy by design.
- Study notes: distinguish this RPC upcall path from the pipefs upcalls in `auth_gss.c`; they serve different user-space helpers and roles.
