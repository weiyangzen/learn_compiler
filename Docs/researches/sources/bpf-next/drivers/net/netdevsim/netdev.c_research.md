# Research: sources/bpf-next/drivers/net/netdevsim/netdev.c

Source group: `group-002690-6b5b05f9d2fd`
Grouped report: `Docs/researches/groups/group-002690-6b5b05f9d2fd_research.md`

## `sources/bpf-next/drivers/net/netdevsim/netdev.c`
This is the main netdevsim network-device implementation: transmit/receive forwarding between peers, NAPI/page-pool queue setup, VF configuration, queue reset experiments, debugfs controls, and registration/teardown for PF/VF ports. Important areas are `nsim_start_xmit()` and peer forwarding, queue lifecycle (`nsim_queue_*`, `nsim_init_napi()`, `nsim_queue_mgmt_ops`), feature-specific integrations (`nsim_macsec_init`, `nsim_ipsec_init`, `nsim_psp_init`, `nsim_bpf_init`), and the exported create/destroy path. Dependencies span core netdevice APIs, NAPI, page_pool, rtnl/debugfs, ethtool TCP data split config, and other netdevsim modules. Risks/study notes: queue-reset modes intentionally exercise unusual NAPI/page-pool sequencing, TX backpressure depends on queue-count symmetry, MTU changes are constrained by XDP frag support, and several debugfs files (`queue_reset`, `pp_hold`, `vlan`) are test harnesses rather than production behavior.
