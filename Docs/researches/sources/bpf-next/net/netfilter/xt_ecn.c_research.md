# Research: sources/bpf-next/net/netfilter/xt_ecn.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_ecn.c`
- Purpose: `ecn` match for IP ECN bits and TCP ECE/CWR flags.
- Key symbols: `match_tcp()` parses TCP header flags; `match_ip()` and `match_ipv6()` extract ECN bits from IPv4 TOS / IPv6 flow label; `ecn_mt4/6()` compose these checks.
- Dependencies/integration: IPv4/IPv6 have separate `checkentry` functions because they inspect `ipt_ip` / `ip6t_ip6` rule metadata to ensure TCP-only flag matching.
- Risks/study notes: validator rejects unsupported `operation`/`invert` bits and prevents matching TCP flags on non-TCP rules; TCP parsing failure does not hotdrop, unlike some other matches.
