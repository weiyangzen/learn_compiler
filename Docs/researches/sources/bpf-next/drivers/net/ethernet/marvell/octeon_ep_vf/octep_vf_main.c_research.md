# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_main.c`
Purpose: top-level VF netdriver lifecycle for probe/remove, open/stop, MSI-X/NAPI, mailbox-mediated admin operations, and data-path transmit. Key symbols/config: `octep_vf_pci_id_tbl`, `octep_vf_netdev_ops`, `octep_vf_setup_irqs()`, `octep_vf_napi_poll()`, mailbox wrappers like `octep_vf_set_rx_state()`, and `octep_vf_probe()` / `octep_vf_remove()`. Dependencies/integration: combines chip-specific `hw_ops`, VF mailbox protocol, queue allocators/completion code, and netdevice registration; feature flags are derived from firmware-reported offloads. Risks/study notes: TX SG error cleanup in `octep_vf_start_xmit()` uses indices differently from the map path and deserves close audit, link admin/oper state is split across mailbox calls and carrier updates, and TX-timeout recovery manually `netdev_hold()`/`netdev_put()`s the interface around scheduled work.
