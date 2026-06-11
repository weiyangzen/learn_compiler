# Research: sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ibmveth.c`
Purpose: IBM Power virtual Ethernet driver for VIO/PHYP environments. It implements hypervisor-backed TX/RX queues, buffer-pool management, ethtool/sysfs controls, offload negotiation, MTU/channel changes, and KUnit tests.

- Important symbols: open/close/reset path (`ibmveth_open`, `ibmveth_close`, `ibmveth_reset`), RX buffer management (`ibmveth_replenish_buffer_pool`, `ibmveth_remove_buffer_from_pool`, `ibmveth_rxq_get_buffer`, `ibmveth_poll`), TX path (`ibmveth_start_xmit`, `ibmveth_send`), feature toggles (`ibmveth_set_csum_offload`, `ibmveth_set_tso`, `ibmveth_set_features`), probe/remove, sysfs pool handlers, and embedded KUnit tests at file end.
- Configuration: module params `tx_copybreak`, `rx_copybreak`, `rx_flush`, `old_large_send`; feature discovery via hypervisor attributes from `h_illan_attributes`; runtime queue count via `netif_set_real_num_tx_queues`; KUnit support under `CONFIG_IBMVETH_KUNIT_TEST`.
- Dependencies: hypervisor calls and VIO plumbing from `ibmveth.h`, `asm/hvcall.h`, `asm/vio.h`, and IOMMU/firmware helpers; standard netdev/NAPI/GRO/skb APIs; sysfs kobject support.
- Integration role: this is a standalone virtual NIC driver, not related to the EMAC/MAL stack. It presents one VIO-backed netdev, maintains several RX buffer pools, submits/harvests hypervisor buffers, and uses long-term mapped TX buffers per TX queue.
- Risks: RX replenish/error handling is subtle, especially multi-buffer hcall fallback and correlator-based pool/index ownership. Many configuration changes restart the device synchronously. TX path copies the entire skb into per-queue long-term buffers instead of mapping skb fragments directly. Some warnings schedule reset work on structural inconsistencies. Sysfs pool mutation closes/reopens the device under RTNL.
- Study notes: the core design is “queue of correlators into buffer pools.” Read `ibmveth_replenish_buffer_pool`, `ibmveth_rxq_harvest_buffer`, and `ibmveth_poll` as a set. The KUnit tests only cover invalid correlator/null-buffer error paths, not happy-path dataplane logic.
