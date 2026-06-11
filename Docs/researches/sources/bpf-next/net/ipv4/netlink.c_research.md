# Research: sources/bpf-next/net/ipv4/netlink.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/netlink.c`
- Purpose: helper for rtnetlink route lookup request parsing of `ip_proto`.
- Important symbols: `rtm_getroute_parse_ip_proto()` accepts only TCP/UDP plus ICMP for `AF_INET` and ICMPv6 for `AF_INET6`, otherwise emits extack `"Unsupported ip proto"`.
- Dependencies/configuration: netlink attr parsing plus `CONFIG_IPV6` gating.
- Integration role: exported utility used by route-get netlink handlers elsewhere to validate L4 protocol selectors.
- Risks: deliberately narrow protocol allowlist; callers must handle `-EOPNOTSUPP`.
- Study notes: tiny but ABI-relevant because it defines accepted rtnetlink protocol values and extack text.
