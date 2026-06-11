# Research: sources/bpf-next/include/linux/sunrpc/auth_gss.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/auth_gss.h`
Purpose: defines client-side RPCSEC_GSS wire structures and per-credential/context state. Important symbols/config: `enum rpc_gss_proc`, `enum rpc_gss_svc`, `struct rpc_gss_wire_cred`, `struct rpc_gss_init_res`, `struct gss_cl_ctx`, and `struct gss_cred`. Dependencies/integration: layers RPCSEC_GSS on top of `auth.h`, `svc.h`, and `gss_api.h`, carrying both wire context handles and internal GSS contexts. Risks/study notes: sequence numbers, windows, expiry, and RCU-protected context pointers are correctness-critical; integrity/privacy service selection changes request/response wrapping behavior.
