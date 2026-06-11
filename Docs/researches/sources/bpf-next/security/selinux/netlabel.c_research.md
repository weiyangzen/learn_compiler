# Research: sources/bpf-next/security/selinux/netlabel.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/netlabel.c`
Purpose: SELinux/NetLabel glue for translating between packet/socket labels and SELinux SIDs, caching conversions, and driving labeling during socket lifecycle and packet I/O.

Important symbols/configuration: socket-side cache lives in `sk_security_struct->nlbl_secattr` and `nlbl_state`; `selinux_netlbl_skbuff_getsid()`/`setsid()` handle packet label ingress/egress; `selinux_netlbl_socket_post_create()`, `_connect*()`, `_inet_conn_request()`, and SCTP helpers keep transport state aligned with labeling behavior.

Dependencies/integration: depends on NetLabel APIs, socket internals, SELinux object security accessors, and `security_netlbl_sid_to_secattr()` / `_secattr_to_sid()` from `security.h`; complements AVC permission checks in receive paths.

Risks/study notes: behavior changes sharply with `netlbl_enabled()` and family checks; cached secattrs must match current socket SID or they are ignored; many paths return success for unsupported families, so correctness depends on callers layering additional checks.
