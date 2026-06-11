# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_rpfilter.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_rpfilter.c`
Purpose: IPv6 reverse-path filter xtables match.

Important symbols/configuration: `rpfilter_lookup_reverse6` constructs a reverse `flowi6` lookup keyed from packet source, honors flags like `XT_RPFILTER_VALID_MARK`, `XT_RPFILTER_LOOSE`, and `XT_RPFILTER_ACCEPT_LOCAL`, special-cases link-local and local routes, and compares resulting egress device to ingress; `rpfilter_mt` skips loopback and unspecified-source packets; `rpfilter_check` restricts use to `raw` or `mangle` tables.

Dependencies: IPv6 FIB/route lookup, l3mdev helpers, xt_rpfilter ABI.

Integration role: anti-spoofing / source-validation match for IPv6 ingress filtering.

Risks: semantics vary materially with flags and routing topology; local, link-local, and l3mdev cases are special-cased and easy to misread; the match relies on current routing state rather than packet metadata alone.

Study notes: focus on `rpfilter_lookup_reverse6`; the rest is policy scaffolding around it.
