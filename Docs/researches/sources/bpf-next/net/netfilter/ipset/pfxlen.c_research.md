# Research: sources/bpf-next/net/netfilter/ipset/pfxlen.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/pfxlen.c`
- Purpose: supplies shared prefix-length lookup tables and IPv4 range-to-CIDR conversion utilities for ipset modules.
- Important symbols: `ip_set_netmask_map[]`, `ip_set_hostmask_map[]`, and `ip_set_range_to_cidr`; both tables are exported GPL symbols and populated from the `PREFIXES_MAP` macro.
- Dependencies: `union nf_inet_addr` layout from `pfxlen.h`; byte-order handling via `htonl`; callers depend on helper macros like `ip_set_netmask()` / `ip_set_hostmask()`.
- Integration role: the hash:* modules above call these tables/helpers to mask addresses and to decompose host-order IPv4 ranges into minimal CIDR blocks.
- Risks: `ip_set_range_to_cidr` only handles IPv4 host-order `u32` inputs; `/0` is not returned by the generic helper, so callers that need full-range `/0` must special-case it, as `hash_netportnet4_range_to_cidr` does.
- Study notes: hostmask and netmask tables share the same raw constants but are interpreted differently by caller-side helpers/macros.
