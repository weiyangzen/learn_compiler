# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.c

Source group: `group-002636-797f109a21f4`
Grouped report: `Docs/researches/groups/group-002636-797f109a21f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_rep.c`
- Purpose: EF100 VF representor implementation backed by MAE/mport switching. It creates representor netdevices, tracks pseudo-RX queues in software, forwards TX into the parent PF datapath, and integrates TC/devlink.
- Important symbols/configuration: `efx_ef100_rep_netdev_ops` provides ndo open/close/xmit/stats/TC hooks; `efx_ef100_rep_create_netdev()`/`efx_ef100_vfrep_create()` allocate and register representors; `efx_ef100_configure_rep()` resolves VF `mport` and installs a default MAE rule; `efx_ef100_rep_rx_packet()` queues received SKBs into a software ring limited by `rx_pring_size`; `efx_ef100_rep_poll()` drains that list via NAPI; helper predicates `ef100_mport_on_local_intf()` and `ef100_mport_is_vf()` classify mports.
- Dependencies: parent EF100 netdev transmit helper, MAE lookup/enumeration, TC rule management, devlink-port helpers, `rx_common.h`, and Linux NAPI/netdev APIs.
- Integration role: representors are a PF-only control/data-plane extension layered on top of MAE-capable EF100 devices, letting switchdev/flower offload steer VF traffic into separate netdevices.
- Risks: RX delivery uses copied SKBs and a software queue, so bursty traffic can trigger drops when `write_index - read_index > rx_pring_size`; list walks for `efx_ef100_find_rep_by_mport()` require caller-held `rcu_read_lock()` plus internal spinlock; representor TX stats count attempts, not successful hardware completion.
- Study notes: read with `ef100_probe_netdev_pf()` in mind. The representor RX path is intentionally simple: queue SKB copies, schedule NAPI, then inject via `netif_receive_skb_list()`.
