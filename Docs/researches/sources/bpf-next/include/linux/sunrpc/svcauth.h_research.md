# Research: sources/bpf-next/include/linux/sunrpc/svcauth.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svcauth.h`
Purpose: server-side authentication framework, including per-request credentials, auth domains, flavor ops, and helper hashing. Important symbols/config: `struct svc_cred`, `struct auth_domain`, `enum svc_auth_status`, `struct auth_ops`, `init_svc_cred()`, `free_svc_cred()`, registration APIs, and hash helpers `hash_str()`/`hash_mem()`. Dependencies/integration: depends on string/cache/GSS/client/stringhash/cred infrastructure and is wired into `svc_rqst` processing. Risks/study notes: `svc_cred` owns group info, principal strings, and mech refs manually; auth status codes can mean proceed, drop, close, or fully-complete reply; the hash helpers use non-stable in-kernel hashes but only for internal tables.
