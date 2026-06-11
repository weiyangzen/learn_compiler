# Research: sources/bpf-next/net/sched/act_skbmod.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_skbmod.c`
- Purpose: edits skb data rather than metadata: destination/source MAC, EtherType, MAC swap, or ECN CE marking.
- Important symbols/deps: `tcf_skbmod_init()` parses MAC / EtherType attrs plus mode flags from `tc_skbmod`, collapses them into one allowed flag class, and swaps params via RCU. `tcf_skbmod_act()` computes the maximum writable header span, enforces writability with `skb_ensure_writable()`, then updates Ethernet headers or calls `INET_ECN_set_ce()`.
- Risks/study notes: ECN mode is IP-only; MAC-edit modes are Ethernet-only and otherwise silently no-op via `goto out`. Flag precedence is important: `SKBMOD_F_SWAPMAC` or `SKBMOD_F_ECN` in `parm->flags` override the attribute-derived combination. No hardware offload mapping is provided here.
