# Research: sources/bpf-next/drivers/net/ethernet/ti/netcp_core.c

Source group: `group-002669-a38e9c1c2673`
Grouped report: `Docs/researches/groups/group-002669-a38e9c1c2673_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/netcp_core.c`
- Keystone NETCP core driver. It owns platform probing, DT-driven interface creation, module registration/probing/attach/release, Navigator queue/DMA resource setup, NAPI RX/TX completion handling, TX/RX hook execution, address/VLAN propagation, and netdev ops.
- Important symbols: `netcp_module_probe()` and the global `netcp_modules` registry implement the plugin architecture; `netcp_setup_navigator_resources()` wires queues/pools/channels; `netcp_process_one_rx_packet()` and `netcp_tx_submit_skb()` are the main data path; `netcp_ndo_open/stop/start_xmit()` expose the netdev contract.
- Dependencies: TI QMSS/Navigator DMA APIs (`knav_queue_*`, `knav_pool_*`, `knav_dma_*`), DT helpers, runtime PM, and callbacks defined by `struct netcp_module`.
- Integration role: this is the reusable fabric under Keystone NETCP Ethernet modules. Modules provide protocol/hardware-specific behavior; the core handles packet movement, netdev registration, and module orchestration.
- Risks/study notes: the code repeatedly stores pointers in 32-bit descriptor SW data fields, and comments explicitly say this will not work on 64-bit machines; `netcp_process_one_rx_packet()` initializes `pkt_sz` to 0 and never populates it from the descriptor before comparing it to accumulated fragment size, so the length check is ineffective; `netcp_ndo_start_xmit()` returns negative errno values on some failures even though `ndo_start_xmit` is a `netdev_tx_t`, which is an API-shape hazard.
