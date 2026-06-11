# Research: sources/bpf-next/include/linux/netdevice_xmit.h

Source group: `group-003791-d4683f621208`
Grouped report: `Docs/researches/groups/group-003791-d4683f621208_research.md`

## `sources/bpf-next/include/linux/netdevice_xmit.h`
Small companion header defining per-execution transmission bookkeeping carried in softnet/current task context.

- Important symbols: `struct netdev_xmit` with `recursion`, `more`, optional `skip_txqueue`, `sched_mirred_nest`/`sched_mirred_dev[]`, and `nf_dup_skb_recursion`.
- Configuration gates: `CONFIG_NET_EGRESS`, `CONFIG_NET_ACT_MIRRED`, and `CONFIG_NF_DUP_NETDEV` add extra recursion/loop-prevention state; `MIRRED_NEST_LIMIT` is defined when mirroring is enabled.
- Dependencies: only forward-declares `struct net_device`; designed to be embedded in `softnet_data` and `current->net_xmit`.
- Integration role: `netdevice.h` uses this state for recursion limiting and `xmit_more` batching behavior. It is part of the transmit reentrancy/safety machinery rather than driver ABI.
- Risks: recursion fields are protection against self-induced loops from mirroring/duplication/stacked transmit paths; misuse or missing resets in implementation code elsewhere would permit runaway recursion or wrong batching semantics.
- Study notes: read together with `dev_xmit_recursion*()` and `netdev_xmit_{set_,}more()` in `netdevice.h`.
