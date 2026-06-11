# Research: sources/bpf-next/fs/nfsd/nfs4idmap.c

Source group: `group-003618-a80d5826ddd2`
Grouped report: `Docs/researches/groups/group-003618-a80d5826ddd2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4idmap.c`
- **Purpose:** Provides NFSv4 name↔UID/GID mapping using sunrpc caches plus optional numeric fallback for `AUTH_SYS`.
- **Important symbols/configuration:** `nfs4_disable_idmapping` is a module parameter controlling whether `sec=sys` prefers raw numeric ids; `struct ent` is the shared cache record for both directions; `idtoname_cache_template` and `nametoid_cache_template` define the two cache instances.
- **Cache behavior:** `idtoname_*` maps `(authname,type,id) -> name`; `nametoid_*` maps `(authname,type,name) -> id`. Both use upcalls (`sunrpc_cache_pipe_upcall_timeout`) and parse replies from userspace via `qword_get`, expiry parsing, and negative cache markers.
- **Dependencies:** Relies on sunrpc cache helpers, `svc_rqst` request context, per-net NFSD cache pointers in `struct nfsd_net`, and user-namespace helpers (`make_kuid`, `make_kgid`, `from_kuid_munged`, `from_kgid_munged`).
- **Integration role:** Exported helpers `nfsd_map_name_to_uid()`, `nfsd_map_name_to_gid()`, `nfsd4_encode_user()`, and `nfsd4_encode_group()` are the bridge between NFSv4 owner/group strings on the wire and kernel ids used by permission and attribute code elsewhere.
- **Behavioral details:** Mapping is scoped by request auth domain (`rqst_authname()`), not just the raw name/id. For `AUTH_SYS` and `nfs4_disable_idmapping=true`, decode attempts `numeric_name_to_id()` first and encode returns ASCII numeric ids directly.
- **Risks:** Correctness depends on userspace idmapper availability and response format; negative caching is easy to misunderstand; `idmap_lookup()` has retry logic for `-ETIMEDOUT`; request deferral must be disabled (`WARN_ON_ONCE(RQ_USEDEFERRAL)`) because NFSv4 cannot legally drop requests here.
- **Study notes:** Read `do_name_to_id()` and `encode_name_from_id()` first; they show the policy split between numeric fast-path and cache-backed idmapping.
