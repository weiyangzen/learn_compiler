# Research: sources/bpf-next/include/linux/sunrpc/gss_api.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/gss_api.h`
Purpose: mechanism-independent kernel GSS-API layer used by RPCSEC_GSS. Important symbols/config: `struct gss_ctx`, `struct rpcsec_gss_oid`, `struct rpcsec_gss_info`, `struct pf_desc`, `struct gss_api_mech`, `struct gss_api_ops`, plus mech registration and pseudoflavor mapping APIs. Dependencies/integration: sits between RPC auth code and concrete mechanisms, using XDR buffers/messages for MIC/wrap/unwrap operations. Risks/study notes: mechanism references must be balanced with `gss_mech_put()`; pseudoflavor/service/datatouch mappings are protocol-significant; mechanism ops own the hard crypto/security semantics.
