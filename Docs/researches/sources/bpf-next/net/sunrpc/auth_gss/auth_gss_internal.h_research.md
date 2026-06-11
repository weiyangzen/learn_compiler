# Research: sources/bpf-next/net/sunrpc/auth_gss/auth_gss_internal.h

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/auth_gss_internal.h`
- Purpose: tiny parsing helpers for upcall/downcall blobs and imported GSS context payloads.
- Important symbols/config:
  - `simple_get_bytes()`: bounds-checked cursor advance plus copy.
  - `simple_get_netobj_noprof()`: parses a length-prefixed blob into an allocated `xdr_netobj`.
  - `simple_get_netobj(...)`: wrapped through `alloc_hooks(...)`.
- Dependencies: `ERR_PTR` error style, XDR netobj type, kernel allocators.
- Integration role: shared low-level decoder used by `auth_gss.c` and Kerberos context import code.
- Risks: callers own all allocated `dest->data`; partial parse failure paths must free prior allocations.
- Study notes: this file is the core cursor API for the binary blobs passed from user-space helpers.
