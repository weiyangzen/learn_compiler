# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_netiface.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_netiface.c`
- Purpose: implements `hash:net,iface`, matching a network plus interface name, with optional `physdev`, wildcard interface prefix matching, `/0` support, and `nomatch`.
- Important symbols: split hashed/full element structs (`*_elem_hashed` vs `*_elem`) so the interface string is not part of fixed key length supplied to the generator; `IP_SET_HASH_WITH_MULTI` and `HKEY_DATALEN` enable multi-match handling; `STRSCPY`, `get_physindev_name`, `get_physoutdev_name`.
- Dependencies: bridge netfilter helpers when `CONFIG_BRIDGE_NETFILTER` is enabled; generic hash layer; netlink policies for `IFACE`, `CIDR`, and `CADT_FLAGS`.
- Integration role: packet path extracts IP and either logical in/out interface or bridge physical interface depending on `IPSET_FLAG_PHYSDEV`; userspace path inserts/tests exact or wildcarded interface names and can expand IPv4 ranges into CIDR blocks.
- Risks: wildcard comparison is prefix-based `strncmp(..., strlen(ip1->iface))`, so stored wildcard string length defines match domain; empty interface names are rejected; physdev path silently depends on bridge-netfilter availability and skb bridge metadata.
- Study notes: `++*multi` inside equality indicates the generic layer may use multiplicity/order-sensitive comparisons for same hashed key; `/0` is allowed here because `IP_SET_HASH_WITH_NET0` is enabled.
