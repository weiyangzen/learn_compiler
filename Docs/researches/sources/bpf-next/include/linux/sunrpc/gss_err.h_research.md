# Research: sources/bpf-next/include/linux/sunrpc/gss_err.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/gss_err.h`
Purpose: carries GSS-API major status, supplementary bits, and service/credential flag constants derived from Kerberos/GSS headers. Important symbols/config: `OM_uint32`, `GSS_S_*`, `GSS_CALLING_ERROR()`, `GSS_ROUTINE_ERROR()`, `GSS_ERROR()`, and context/credential usage flags. Dependencies/integration: pure constant header used by GSS/Kerberos code. Risks/study notes: bit offsets and masks are ABI-like and must remain exact; this is a definition set, not an implementation.
