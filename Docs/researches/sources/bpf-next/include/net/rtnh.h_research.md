# Research: sources/bpf-next/include/net/rtnh.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/rtnh.h`
- Purpose: tiny helper header for iterating and validating `struct rtnexthop` blocks inside rtnetlink route attributes.
- Important symbols: `rtnh_ok()`, `rtnh_next()`, `rtnh_attrs()`, `rtnh_attrlen()`.
- Dependencies/integration: depends on `linux/rtnetlink.h` layout and `NLA_ALIGN` rules from netlink headers; intended for route parsing code.
- Risks: all helpers assume caller maintains correct `remaining` length accounting; misuse can walk misaligned or truncated nested route attributes.
- Study notes: this is essentially the `nlattr`-style iterator API for next-hop arrays.
