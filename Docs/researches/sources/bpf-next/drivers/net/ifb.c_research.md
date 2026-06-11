# Research: sources/bpf-next/drivers/net/ifb.c

Source group: `group-002683-4b61182fb545`
Grouped report: `Docs/researches/groups/group-002683-4b61182fb545_research.md`

## `sources/bpf-next/drivers/net/ifb.c`
- Purpose: Intermediate Functional Block virtual netdevice for redirecting/shaping traffic, mainly to apply qdiscs and policies to redirected ingress traffic.
- Important symbols/config: `struct ifb_q_private` owns per-queue receive/transmit skb queues, tasklet, and per-queue stats; `ifb_xmit()` enqueues redirected skb objects; `ifb_ri_tasklet()` reinjects them via `dev_queue_xmit()` or `netif_receive_skb()`.
- Dependencies/integration: Integrates with the generic netdevice stack, ethtool stats, rtnl link creation (`kind = "ifb"`), packet scheduling, and netfilter ingress/egress skip flags; module parameter `numifbs` creates legacy one-queue instances at init.
- Risks/study notes: Reinjection logic intentionally manipulates classifier/netfilter state to avoid loops; queue/tasklet synchronization and dropped-packet accounting are the key behaviors to study; this is not 802.15.4-specific and serves as a virtual traffic-shaping device.
