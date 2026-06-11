# Research: sources/bpf-next/net/sctp/bind_addr.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/bind_addr.c`
Purpose: manages SCTP bind-address collections for endpoints and associations, including copy/duplication, scope filtering, raw parameter serialization, conflict checks, and wildcard handling.

Important symbols/configuration:
- `struct sctp_bind_addr` holds a shared port plus address list of `sctp_sockaddr_entry`.
- `sctp_bind_addr_copy()` copies only addresses valid for a requested scope and address-family policy, with NAT-oriented fallback from global to link scope.
- `sctp_add_bind_addr()/del_bind_addr()/bind_addr_free()` manage list membership and RCU-safe deletion.
- `sctp_bind_addrs_to_raw()` and `sctp_raw_to_bind_addrs()` convert between list form and SCTP INIT/COOKIE address parameters.
- Matching helpers: `sctp_bind_addr_match()`, `..._conflict()`, `..._state()`, `sctp_find_unmatch_addr()`, `sctp_is_any()`, `sctp_in_scope()`, `sctp_scope()`.

Dependencies:
- SCTP AF abstraction, socket/network scope policy, IPv4/IPv6 support, RCU list iteration.

Integration role:
- Used by endpoint creation, association initialization/update, cookie processing, and address-conflict/bind validation paths.

Risks:
- Address matching semantics depend on socket family and SCTP PF ops; wildcard behavior is intentional and nontrivial.
- Serialization/deserialization depends on parameter-family dispatch; malformed raw params return `-EINVAL`.
- Scope filtering behavior changes with `net->sctp.scope_policy`.

Study notes:
- Treat this as address-set policy logic, not just list utilities.
- `sctp_copy_one_addr()` is the key bridge between scope rules and actual list population.
