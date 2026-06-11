# Research: sources/bpf-next/include/net/inet_sock.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/inet_sock.h`
- Purpose: base IPv4/INET socket state, request-socket extension, corking state, and many small policy helpers.
- Important symbols: `struct ip_options`, `ip_options_rcu`, `inet_request_sock`, `inet_sock`, cork structs, inet flag bit definitions/macros, DSCP accessors, address-binding helpers, and request-mark/bound-device logic.
- Dependencies/integration: extends `struct sock`; integrates IPv6 sidecar state when enabled, IP options, multicast membership, and flow-based corking.
- Risks/study notes: `inet_sock` field aliases map directly into `sock_common`, so external code depends on layout; `sk_to_full_sk()` special-cases SYN-RECV/TIME-WAIT, which is easy to overlook in generic socket consumers.
