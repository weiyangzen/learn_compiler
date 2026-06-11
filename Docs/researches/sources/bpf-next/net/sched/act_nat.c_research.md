# Research: sources/bpf-next/net/sched/act_nat.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_nat.c`
- Purpose: stateless IPv4 NAT action that rewrites source or destination addresses based on a mask, then repairs transport checksums for TCP/UDP and selected ICMP error payloads.
- Important symbols/deps: `tcf_nat_init()` stores `old_addr`, `new_addr`, `mask`, direction flags, and control action in an RCU-replaced `tcf_nat_parms`; `tcf_nat_act()` uses `ip_hdr()`, `inet_proto_csum_replace4()`, and `csum_replace4()` to rewrite headers.
- Risks/study notes: only IPv4 is handled here; ICMP inner-header fixup is partial and explicitly marked `/* XXX Fix up the inner checksums. */`. Nonmatching fragmented non-ICMP packets bypass transport fixups. The address match expression `!((old_addr ^ addr) & mask)` is the key condition to understand.
