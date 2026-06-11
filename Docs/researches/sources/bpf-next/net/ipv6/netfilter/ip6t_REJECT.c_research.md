# Research: sources/bpf-next/net/ipv6/netfilter/ip6t_REJECT.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/netfilter/ip6t_REJECT.c`
Purpose: legacy ip6tables `REJECT` target for IPv6.

Important symbols/configuration: `reject_tg6` maps user-selected reject modes to `nf_send_unreach6` or `nf_send_reset6`; `reject_tg6_check` rejects unsupported `ECHOREPLY` and enforces TCP-only use of `TCP_RESET`. Registered only for `filter` table local-in/forward/local-out hooks.

Dependencies: xtables target API and generic IPv6 reject helpers in `nf_reject.h`.

Integration role: terminal action for legacy IPv6 filter rules that want active rejection instead of silent drop.

Risks: semantics depend on proper rule proto qualification for `TCP_RESET`; the target always returns `NF_DROP` after possibly emitting a response.

Study notes: minimal wrapper around shared reject helpers; most behavior lives outside this file.
