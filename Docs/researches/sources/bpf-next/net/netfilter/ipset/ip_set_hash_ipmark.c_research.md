# Research: sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmark.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_hash_ipmark.c`
- Purpose: implements the `hash:ip,mark` ipset type as a loadable netfilter/ipset module, with separate IPv4 and IPv6 element layouts keyed by address plus skb mark.
- Important symbols: `hash_ipmark4_elem`, `hash_ipmark6_elem`; `hash_ipmark{4,6}_{kadt,uadt}` for packet-path vs netlink-path ADT operations; module registration via `hash_ipmark_type`; revision window `0..3`, with bucket/initval-era features enabled at rev 3.
- Configuration and dependencies: relies on `ip_set_hash_gen.h` after defining `HTYPE`, `MTYPE`, `HOST_MASK`, and `IP_SET_HASH_WITH_MARKMASK`; uses netlink attribute policies for `MARKMASK`, sizing, timeout, counters/comment/skbinfo extensions.
- Integration role: kernel fast path extracts `skb->mark`, masks it with per-set `markmask`, then dispatches to generic hash ADT handlers; userspace path supports single entry, IPv4 ranges, and IPv4 CIDR expansion, while IPv6 intentionally forbids ranges and only accepts full-host CIDR (`128`).
- Risks: masked mark can collapse many logical inputs to one key; `e.mark == 0 && e.ip == 0` is rejected on userspace insert, so all-zero tuples are invalid; range expansion is bounded by `IPSET_MAX_RANGE` and resumes through `h->next` on `-ERANGE`.
- Study notes: `*_data_next` is meaningful only for resumable range iteration; IPv6 `data_next` is empty because no address range retry path exists here.
