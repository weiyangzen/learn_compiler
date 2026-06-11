# Research: sources/bpf-next/drivers/net/netdevsim/psample.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/psample.c`
Implements synthetic psample traffic generation for netdevsim devices. `nsim_dev_psample_skb_build()` fabricates an Ethernet/IPv4/UDP packet, `nsim_dev_psample_md_prepare()` fills optional metadata fields, and delayed work periodically emits samples through a chosen psample group once enabled via debugfs. Dependencies are psample APIs, devlink netns access, debugfs, and delayed work; integration lives under `nsim_dev->psample`. Risks/study notes: enablement grabs a psample group dynamically and refuses re-enable while active; metadata maxima (`out_tc_occ_max`, `latency_max`) are used as bitmasks via `rand & (max - 1)`, so non-power-of-two values skew distributions.
