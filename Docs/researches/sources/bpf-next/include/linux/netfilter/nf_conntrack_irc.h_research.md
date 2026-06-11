# Research: sources/bpf-next/include/linux/netfilter/nf_conntrack_irc.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netfilter/nf_conntrack_irc.h`
IRC conntrack helper/NAT interop header.

- Important symbols: `IRC_PORT`, `nf_nat_irc_hook_fn`, and `nf_nat_irc_hook`.
- Dependencies: netfilter core, skb, and conntrack expectation support.
- Integration role: mirrors the Amanda/FTP pattern: the conntrack helper can invoke protocol-specific NAT rewriting/expectation logic through an optional RCU hook.
- Risks: as with other helper hook headers, ABI is implicit in the callback signature and presence is dynamic.
- Study notes: useful as a minimal example of the helper-to-NAT decoupling pattern.
