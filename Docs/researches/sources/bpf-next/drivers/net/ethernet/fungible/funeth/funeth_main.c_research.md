# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_main.c

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_main.c`
Purpose: primary `funeth` driver implementation. It owns PCI probe/remove, port creation, queue/IRQ lifecycle, RSS/resource setup, netdev ops, SR-IOV VF control, link event handling, and datapath up/down orchestration.

Important symbols/configuration:
- Admin queue sizing: `ADMIN_SQ_DEPTH`, `ADMIN_CQ_DEPTH`, `ADMIN_RQ_DEPTH`.
- Default queue count: `FUN_DFLT_QUEUES`.
- PCI IDs: `funeth_id_table`.
- Port admin helpers:
  - `fun_port_write_cmds()/fun_port_write_cmd()`
  - `fun_port_read_cmds()/fun_port_read_cmd()`
- RSS/resource helpers:
  - `fun_config_rss()`, `fun_destroy_rss()`
  - `fun_init_rss()`, `fun_free_rss()`
  - `fun_reset_rss_indir()`, `fun_rss_set_qnum()`
- IRQ lifecycle:
  - `fun_alloc_qirq()`, `fun_free_qirq()`
  - `fun_alloc_queue_irqs()`, `fun_prune_queue_irqs()`
  - `fun_enable_irqs()`, `fun_disable_irqs()`, `fun_disable_one_irq()`
- Queue lifecycle:
  - `fun_alloc_rings()`, `fun_free_rings()`
  - `fun_advance_ring_state()`
  - `fun_replace_queues()`, `fun_change_num_queues()`
- Device/port resources:
  - `fun_port_create()/destroy()`
  - `fun_eth_create()`, `fun_vi_create()`
  - `fun_create_and_bind_tx()`
- Netdev datapath:
  - `fun_up()`, `fun_down()`
  - `funeth_open()`, `funeth_close()`
  - `fun_get_stats64()`, `fun_change_mtu()`, `fun_set_macaddr()`
  - XDP: `fun_enter_xdp()`, `fun_end_xdp()`, `fun_xdp_setup()`, `fun_xdp()`
- SR-IOV / VF configuration:
  - `fun_set_vf_mac()`, `fun_set_vf_vlan()`, `fun_set_vf_rate()`, `fun_get_vf_config()`
- Probe/remove:
  - `funeth_probe()`, `funeth_remove()`
  - `funeth_sriov_configure()`
- Async control path:
  - `fun_event_cb()`, `fun_service_cb()`
  - `fun_update_link_state()`

Dependencies:
- Linux PCI/netdevice/devlink/BPF/SR-IOV infrastructure.
- Internal modules: devlink wrapper, kTLS, port definitions, queue helpers, TX/RX queue implementations.
- Firmware/admin API heavily drives all resource creation and control plane actions.

Integration role:
- Central coordinator between Linux networking APIs and Fungible firmware resources.
- Owns the state machine that transitions queues from host allocation to device creation to live traffic.
- Bridges async admin notifications into link/carrier updates and dynamic port-count changes.

Risks:
- Complex partial-failure cleanup paths; correctness depends on `state` fields and careful ownership transfer between `fp->{txqs,rxqs,xdpqs}` and temporary `fun_qset`s.
- `fun_free_stats_area()` allocates RX+TX+FEC stats in `fun_init_stats_area()` but frees only RX+TX sized memory; visible size mismatch is a concrete review concern.
- `fun_ktls_init(netdev)` comment says failure is OK, and return value is ignored; capability enablement may silently fail.
- Queue-count changes use incremental swap plus RCU and IRQ disable/enable sequencing; race safety is subtle and tied to NAPI, `synchronize_net()`, and RSS updates.
- `fun_down()` treats absence of installed queues as datapath-down even if netdev is running; callers must understand this distinction.
- XDP enablement changes `max_mtu` and queue topology dynamically; MTU/XDP interactions are enforced only in setup path.

Study notes:
- Read this file first for the overall object graph: `fun_ethdev` -> `fun_dev` -> per-port `net_device` + `funeth_priv`.
- Then follow queue helpers into `funeth_tx.c` / `funeth_rx.c` for the datapath details.
