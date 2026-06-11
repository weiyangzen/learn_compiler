# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmac.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmac.c`
- Purpose: implements `hash:ip,mac` for IPv4 and IPv6, storing exact IP+Ethernet address tuples.
- Important symbols/configuration:
  - Element structs pair IP with MAC, padded through a `foo[2]` union so hashing/equality work over aligned fixed-size storage.
  - Equality/listing helpers compare both address families and MAC via `ether_addr_equal()`.
  - Packet paths require Ethernet skb context and choose source vs destination MAC by `IPSET_DIM_TWO_SRC`.
  - Userspace paths require both `IPSET_ATTR_IP` and `IPSET_ATTR_ETHER`; zero MAC is rejected.
  - Registration: `hash_ipmac_type`, revisions 0..1, with bucket-size/initval support.
- Dependencies/integration:
  - Uses the generic hash template for IPv4 and IPv6.
  - Unlike `hash:ip`, this type does not define netmask/bitmask features; elements are exact tuples.
- Risks/constraints:
  - Kernel-side operations are tied to Ethernet framing and can return `-EINVAL` on non-Ethernet traffic.
  - Exact-tuple semantics mean there is no incomplete-MAC fill behavior here; that behavior exists only in `bitmap:ip,mac`.
  - IPv6 variant’s `data_next()` is empty because ranged retry expansion is not used there.
- Study notes: compare this with `bitmap:ip,mac` to see two distinct design choices for IP+MAC matching: sparse exact hash tuples here vs dense range-backed entries with deferred MAC completion there.
