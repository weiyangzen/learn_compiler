# Research: sources/bpf-next/include/linux/sunrpc/svcauth_gss.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/svcauth_gss.h`
Purpose: server-side GSS authentication support API. Important symbols/config: global and per-net init/shutdown functions plus pseudoflavor registration/lookup (`svcauth_gss_register_pseudoflavor()`, `svcauth_gss_flavor()`). Dependencies/integration: bridges server auth, sockets/transports, and client-side `auth_gss` definitions reused for shared wire structures. Risks/study notes: namespace-scoped lifecycle and pseudoflavor/domain registration must remain synchronized with the wider auth cache machinery.
