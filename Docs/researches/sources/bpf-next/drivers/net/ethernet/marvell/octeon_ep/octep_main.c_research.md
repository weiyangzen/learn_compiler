# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_main.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_main.c`
Purpose: top-level PF netdriver lifecycle for Marvell Octeon EP, covering PCI probe/remove, netdev open/stop, NAPI, MSI-X, SR-IOV, heartbeat, and deferred work. Key symbols/config: `octep_pci_id_tbl`, `octep_netdev_ops`, `octep_setup_irqs()`, `octep_napi_poll()`, `octep_probe()`, `octep_remove()`, `octep_sriov_configure()`, and global workqueue `octep_wq`; device behavior is heavily delegated through `oct->hw_ops` and firmware control helpers in `octep_ctrl_net_*`. Dependencies/integration: ties together queue allocators from `octep_tx.c`/`octep_rx.c`, PF/VF mailbox setup, firmware-ready VSEC probing, and per-chip setup via `octep_device_setup_cn93_pf()` / `octep_device_setup_cnxk_pf()`. Risks/study notes: IRQ handler selection is string-driven in `octep_request_irqs()`, teardown ordering is intricate because link control, workqueues, interrupts, NAPI, and queue memory all interact, and the TX SG DMA error path in `octep_start_xmit()` is easy to audit because cleanup indexing must exactly mirror mapping order.
