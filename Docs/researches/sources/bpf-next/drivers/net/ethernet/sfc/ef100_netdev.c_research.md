# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.c

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_netdev.c`
- Purpose: EF100 Linux netdevice lifecycle and ndo implementation. It opens/closes the datapath, allocates VIs/channels/interrupts, registers the netdev, and connects notifiers, devlink, SR-IOV, and TC representor support.
- Important symbols/configuration: `ef100_net_open()` performs ordered bring-up: interrupts, channels, VI allocation with retry-on-`-EAGAIN`, BAR remap, NAPI, filters, MAC stats, and carrier poll; `ef100_net_stop()` tears that state back down; `__ef100_hard_start_xmit()` selects a TX channel and calls `__ef100_enqueue_skb`; `ef100_netdev_ops` exposes ndo hooks; `ef100_probe_netdev()` allocates/configures `net_device`, enables feature flags, probes PHY/channels/filter table/MAC/devlink/notifiers, and optionally PF-only representor plumbing.
- Dependencies: common `efx` channel, TX/RX, filter, PHY, RSS, devlink, SR-IOV, and TC code; EF100 datapath capability parsing from `ef100_nic.c`; Linux notifier and rtnl APIs.
- Integration role: this is the OS-facing layer above `ef100_nic_type`; it translates generic hardware callbacks into a registered Ethernet interface and coordinates optional PF control-plane features like representors and MAE-driven TC.
- Risks: bring-up has many partial-failure points and compensates by calling `ef100_net_stop()`; VI allocation intentionally restarts with fewer channels, so observed queue topology can shrink; notifier/devlink locking must stay aligned with teardown paths to avoid leaks or stale registrations.
- Study notes: follow `ef100_probe_netdev()` first, then `ef100_net_open()/stop()`. The VI retry path and BAR remap are the most EF100-specific logic here.
