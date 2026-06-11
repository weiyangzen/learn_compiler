# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ip.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ip.c`
- Purpose: implements `hash:ip` for IPv4 and IPv6, with optional netmask/bitmask aggregation and extension support.
- Important symbols/configuration:
  - IPv4 element: `struct hash_ip4_elem { __be32 ip; }`; IPv6 element: `struct hash_ip6_elem { union nf_inet_addr ip; }`.
  - Equality/listing helpers: `hash_ip{4,6}_data_equal()`, `_data_list()`, `_data_next()`.
  - Packet paths: `hash_ip4_kadt()` masks IPv4 with `h->bitmask.ip`; `hash_ip6_kadt()` masks IPv6 via `nf_inet_addr_mask_inplace()`.
  - Userspace paths: IPv4 supports `IP_TO`/`CIDR` range expansion; IPv6 explicitly rejects ranges and only permits host CIDR (`128`).
  - Registration: `hash_ip_type`, revisions 0..6, `create_flags[rev_max] = IPSET_CREATE_FLAG_BUCKETSIZE`.
- Dependencies/integration:
  - Instantiates `ip_set_hash_gen.h` twice, once for IPv4 and once for IPv6, with `IP_SET_EMIT_CREATE` on the IPv6 inclusion so the generic `hash_ip_create` is emitted.
  - Uses both `IP_SET_HASH_WITH_NETMASK` and `IP_SET_HASH_WITH_BITMASK`, so create-time options may specify either but not both.
- Risks/constraints:
  - Zero-valued post-mask addresses are rejected as invalid elements.
  - IPv4 range add can chunk via `IPSET_MAX_RANGE` and `-ERANGE`/`h->next` retry behavior.
  - Behavior is aggregation-sensitive: bitmask or netmask changes what “same element” means.
- Study notes: this file is a clean example of how one set type reuses the generic hash engine for dual-stack variants with minimal custom code.
