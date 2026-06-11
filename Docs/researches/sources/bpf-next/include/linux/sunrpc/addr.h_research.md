# Research: sources/bpf-next/include/linux/sunrpc/addr.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/addr.h`
Purpose: SUNRPC sockaddr conversion, comparison, and presentation-format helpers. Important symbols/config: `rpc_ntop()`, `rpc_pton()`, `rpc_sockaddr2uaddr()`, `rpc_uaddr2sockaddr()`, inline `rpc_get_port()`/`rpc_set_port()`, `rpc_cmp_addr*()`, and `rpc_copy_addr()`. Dependencies/integration: depends on IPv4/IPv6 socket types and `net/ipv6.h`; `CONFIG_IPV6` gates real IPv6 comparison/copy behavior. Risks/study notes: `rpc_cmp_addr()` ignores ports by design; IPv6 link-local comparisons also consider `sin6_scope_id`; `rpc_copy_addr()` assumes the destination buffer is large enough.
