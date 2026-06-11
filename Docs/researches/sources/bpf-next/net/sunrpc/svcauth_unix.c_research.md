# Research: sources/bpf-next/net/sunrpc/svcauth_unix.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/svcauth_unix.c`
- **Purpose:** Implements AUTH_NULL, AUTH_SYS/UNIX, and AUTH_TLS server auth handling, plus two userland-populated caches: client-address-to-domain and UID-to-supplementary-groups.
- **Important symbols:** `unix_domain_find`, `svcauth_unix_set_client`, `svcauth_null_accept`, `svcauth_tls_accept`, `svcauth_unix_accept`, auth ops tables `svcauth_null`, `svcauth_tls`, `svcauth_unix`, cache constructors/destructors `ip_map_cache_create/destroy` and `unix_gid_cache_create/destroy`.
- **Cache/config role:** `auth.unix.ip` maps service class + client IP to an `auth_domain`; `auth.unix.gid` maps UID to a full `group_info`. Both use the generic SunRPC cache framework and userland upcalls for misses.
- **Dependencies/integration:** Uses per-net cache instances from `sunrpc_net`, `svc_xprt` auth-cache attachment (`XPT_CACHE_AUTH` / `xpt_auth_cache`), user namespace mappings, and transport handshake support for AUTH_TLS.
- **Risk points:** Cache miss/error codes deliberately map to different server actions: `-EAGAIN` -> drop/retry, `-ETIMEDOUT`/shutdown-like conditions -> close transport, `-ENOENT` -> deny. AUTH_TLS only permits procedure 0 and mutates transport state by setting `XPT_HANDSHAKE`.
- **Credential semantics:** AUTH_NULL and AUTH_TLS both map to anonymous creds with empty group lists; AUTH_UNIX decodes UID/GID/groups directly from the request, using the transport credential’s user namespace for ID translation.
- **Study notes:** Read in three chunks: domain/cache infrastructure first, `svcauth_unix_set_client` authorization lookup second, then the three `*_accept` functions for protocol-level credential parsing.
