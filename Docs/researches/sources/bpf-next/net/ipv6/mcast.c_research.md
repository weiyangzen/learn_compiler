# Research: sources/bpf-next/net/ipv6/mcast.c

Source group: `group-004080-f338598a2b4d`
Grouped report: `Docs/researches/groups/group-004080-f338598a2b4d_research.md`

## `sources/bpf-next/net/ipv6/mcast.c`
Purpose: core IPv6 multicast/MLD implementation. It manages socket-level group membership, per-device multicast state, MLDv1/v2 query/report processing, source-specific multicast filters, timers/workqueues, procfs views, and per-net control sockets.

Important symbols/configuration: `__ipv6_sock_mc_join/drop`, `__ipv6_dev_mc_inc/dec`, `ip6_mc_source`, `ip6_mc_msfilter`, `inet6_mc_check`, `ipv6_chk_mcast_addr`, `mld_in_v1_mode`, `mld_process_v1/v2`, `mld_send_report`, `mld_send_cr`, `igmp6_event_query/report`, `ipv6_mc_init_dev/destroy_dev`, globals `sysctl_mld_max_msf`, `sysctl_mld_qrv`, defaults `MLD_QI_DEFAULT`, `MLD_QRI_DEFAULT`, `MLD_QRV_DEFAULT`. Locking is explicit via `idev->mc_lock`, RCU list traversal macros, spinlocks for queued skbs, and refcounting on `ifmcaddr6`.

Dependencies: heavy use of IPv6 core (`rt6_lookup`, `icmp6_dst_alloc`, `ipv6_get_lladdr`, `inet6_fill_ifmcaddr`), neighbor discovery (`ndisc_mc_map`), netfilter (`NF_HOOK` on outbound reports), workqueues, per-net raw sockets (`net->ipv6.igmp_sk`, `mc_autojoin_sk`), rtnetlink/procfs.

Integration role: this is the multicast control plane for IPv6 devices and sockets. Socket API operations translate into `ifmcaddr6` state on `inet6_dev`; received MLD queries/reports affect timers and suppression; emitted reports/leaves synchronize host membership with upstream routers and L2 multicast filters.

Risks: complex state machine across MLDv1 fallback, MLDv2 source filters, tomb lists, and delayed work; correctness depends on lock/RCU discipline and paired refcount bumps around delayed work; silent behavioral coupling to sysctls and per-device `force_mld_version`; large surface for race bugs during device teardown, socket close, or query/report requeueing.

Study notes: start from `ipv6_sock_mc_join/drop` and `__ipv6_dev_mc_inc/dec`, then trace source-filter mutation through `ip6_mc_add_src/del_src`, then read the receive path `igmp6_event_query/report` and worker handlers, then the transmit builders `mld_newpack/add_grec/mld_sendpack`. The procfs sections at the bottom are read-only observability helpers.
