# Research: sources/bpf-next/include/linux/netfilter/ipset/pfxlen.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/ipset/pfxlen.h`
Prefix-length utility header for ipset netmask/hostmask operations across IPv4 and IPv6.

- Important symbols: extern lookup tables `ip_set_netmask_map[]` and `ip_set_hostmask_map[]`, helpers `ip_set_netmask()`, `ip_set_netmask6()`, `ip_set_hostmask()`, `ip_set_hostmask6()`, `ip_set_range_to_cidr()`, `ip_set_mask_from_to`, and `ip6_netmask()`.
- Dependencies: netfilter address type (`union nf_inet_addr`), byteorder, and `net/tcp.h`.
- Integration role: shared low-level bitmask math for cidr/range-based ipset operations and IPv6 address masking.
- Risks: functions assume prefix indices are valid for the backing tables; no bounds checks are present here. `ip_set_mask_from_to` mutates its inputs by macro expansion.
- Study notes: the tables are the real data source; this header only exposes efficient access patterns.
