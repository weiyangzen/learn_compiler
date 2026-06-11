# Research: sources/bpf-next/net/ipv6/addrlabel.c

Source group: `group-004076-3da8ef910194`
Grouped report: `Docs/researches/groups/group-004076-3da8ef910194_research.md`

## `sources/bpf-next/net/ipv6/addrlabel.c`
Purpose: IPv6 address label policy table implementing RFC6724-style source-address selection labels, with per-net namespace storage and rtnetlink management.

Important symbols/configuration:
- `struct ip6addrlbl_entry` stores prefix, prefix length, optional `ifindex`, reduced `addrtype` discriminator, label, and RCU linkage.
- `ip6addrlbl_init_table` seeds the default policy set: catch-all `::/0`, ULA, site-local, 6to4, 6bone, Teredo, ORCHID, v4-mapped, v4-compatible, loopback.
- `ipv6_addr_label()` is the lookup API used by source-address selection; it returns `IPV6_ADDR_LABEL_DEFAULT` if no policy matches.
- Mutators are `ip6addrlbl_add()` / `ip6addrlbl_del()` with internal ordered insertion via `__ip6addrlbl_add()`.
- Rtnetlink handlers are `ip6addrlbl_newdel()`, `ip6addrlbl_dump()`, `ip6addrlbl_get()`, registered by `ipv6_addr_label_rtnl_register()`.

Dependencies:
- Uses `ipv6_addr_type()` / `ipv6_prefix_equal()` from core IPv6 helpers.
- Consumed directly by `addrconf.c` source-address selection rule `IPV6_SADDR_RULE_LABEL`.
- Relies on per-net namespace registration (`ipv6_addr_label_ops`) and RTNL/netlink attribute parsing.

Integration role:
- This is policy data, not data plane. It feeds label comparisons during source-address selection and exposes admin control through rtnetlink.
- Ordering matters: entries are kept longest-prefix-first, with interface-specific entries preferred over generic ones at equal prefix length.

Risks:
- Matching truncates `type` to mapped/compat/loopback bits; other address classes rely only on prefix and ifindex.
- Replacement/deletion equality uses normalized prefixes plus `prefixlen` and `ifindex`; callers must expect prefix masking.
- No complex validation beyond family/prefix length/default-label prohibition, so user policy can materially alter address selection outcomes.

Study notes:
- The table is effectively a prioritized policy trie implemented as an ordered hlist.
- Follow `ipv6_addr_label()` into `addrconf.c:ipv6_get_saddr_eval()` to see the exact behavioral impact.
