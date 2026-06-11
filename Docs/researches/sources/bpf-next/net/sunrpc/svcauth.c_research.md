# Research: sources/bpf-next/net/sunrpc/svcauth.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/svcauth.c`
- **Purpose:** Generic server-side authentication dispatcher plus shared `auth_domain` reference-counted lookup table.
- **Important symbols:** `authtab`, `svc_authenticate`, `svc_set_client`, `svc_authorise`, `svc_auth_register`, `svc_auth_unregister`, `svc_auth_flavor`, `svcauth_map_clnt_to_svc_cred_local`, `auth_domain_lookup`, `auth_domain_find`, `auth_domain_put`.
- **Dispatch model:** The credential flavor is decoded from the request, mapped to `struct auth_ops`, then flavor-specific `accept`, `set_client`, and `release` methods drive the request lifecycle.
- **Dependencies/integration:** Plug-in point for auth modules such as `svcauth_unix` and `svcauth_tls`; service request processing in `svc.c` depends on this for both request validation and response verifier emission.
- **Risk points:** `authtab` uses RCU plus module refs; unregistering/auth release ordering matters. `auth_domain_cleanup` only warns on leftovers at module unload, so leaks are detected but not forcibly repaired.
- **Study notes:** This file is small but central: it defines the contract auth backends must satisfy.
