# Research: sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.c

Source group: `group-002927-e3fc32b167fe`
Grouped report: `Docs/researches/groups/group-002927-e3fc32b167fe_research.md`

## `sources/bpf-next/drivers/ntb/hw/amd/ntb_hw_amd.c`
AMD PCIe NTB hardware backend. It implements `ntb_dev_ops`, PCI/MMIO initialization, doorbells, scratchpads, memory windows, link/event handling, MSI/MSI-X/INTx setup, peer coordination via side-info registers, delayed heartbeat polling, and debugfs reporting.

Important symbols/configuration:
- `struct amd_ntb_dev` state is defined in the companion header and used pervasively here.
- `amd_ntb_ops` provides framework hooks for MWs, link, doorbells, and scratchpads.
- `amd_ntb_mw_set_trans()` programs translation/limit registers and verifies writes.
- Link management spans `amd_ntb_get_link_status()`, `amd_poll_link()`, `amd_link_is_up()`, and heartbeat work `amd_link_hb()`.
- Interrupt handling is split across `amd_handle_event()`, `amd_handle_db_event()`, `ndev_interrupt()`, and ISR setup/teardown helpers.
- Side-info helpers (`amd_set_side_info_reg()`, `amd_clear_side_info_reg()`, `amd_init_side_info()`) coordinate peer readiness.
- Probe/remove/shutdown sequence: PCI init -> device init -> side-info init -> `ntb_register_device()`; reverse on teardown.
- `dev_data[]` and `amd_ntb_pci_tbl[]` encode per-device MW layout and endpoint quirks.

Dependencies/integration:
- Implements the hardware side of the generic NTB framework from `drivers/ntb/core.c`.
- Uses PCI config space, BAR0 MMIO, peer MMIO window (`AMD_PEER_OFFSET`), MSI/MSI-X/INTx, delayed work, debugfs.
- PCI IDs cover multiple AMD/Hygon devices.

Risks:
- `ndev_mw_to_bar()` returns `ndev->dev_data->mw_idx << idx`; this looks like a bit-shift, not an index addition/mapping, and is worth scrutiny because BAR mapping correctness is fundamental.
- Several bounds checks use `idx > count` rather than `idx >= count`, allowing one-past-end indices.
- Link semantics depend on a combination of peer event bits and `SIDE_READY`; teardown/load races are explicitly handled but remain subtle.
- Interrupt mode fallback path complexity increases maintenance risk.

Study notes:
- Distinguish framework-visible state (`ntb_dev_ops`) from AMD-private coordination (`peer_sta`, side-info register, reserved highest DB bit).
- The reserved highest doorbell bit is used as a peer-driver unload signal, not as a client-visible doorbell.
