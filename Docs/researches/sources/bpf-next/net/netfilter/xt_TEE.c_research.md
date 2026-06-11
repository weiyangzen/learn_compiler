# Research: sources/bpf-next/net/netfilter/xt_TEE.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_TEE.c`
- Purpose: `TEE` target duplicating packets to another gateway/interface.
- Key symbols: per-net `struct tee_net`, `struct xt_tee_priv`, `tee_tg4/6()`, netdevice notifier updating cached output ifindex, static key `xt_tee_enabled`.
- Dependencies: packet duplication helpers `nf_dup_ipv4/ipv6`, per-net subsystem registration, netdevice notifier lifecycle.
- Integration role: side-effect target creating a cloned packet copy while original continues.
- Risks/study notes: `gw` cannot be zero address; optional output interface is tracked by name and can become `-1` across rename/unregister events until notifier updates it.
