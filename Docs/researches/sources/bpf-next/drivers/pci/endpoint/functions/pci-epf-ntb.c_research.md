# Research: sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-ntb.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-ntb.c`
- Purpose: EPF driver that turns a SoC with two PCIe endpoint controllers into an NTB bridge, exposing config/scratchpad/doorbell/memory-window BARs so two hosts can communicate through the device.
- Important symbols/config: `struct epf_ntb`, per-interface `struct epf_ntb_epc`, shared control ABI `struct epf_ntb_ctrl`; command protocol uses `COMMAND_*`, `COMMAND_STATUS_*`, `LINK_STATUS_UP`; configfs attributes expose `spad_count`, `db_count`, `num_mws`, `mw1..mw4`.
- Dependencies/integration: built on EPC/EPF helpers such as `pci_epc_set_bar()`, `pci_epc_map_addr()`, `pci_epc_map_msi_irq()`, `pci_epf_alloc_space()`; bind path is `epf_ntb_bind() -> epf_ntb_epc_create() -> BAR discovery -> config/SPAD alloc -> per-interface init`; runtime host control is polled by `epf_ntb_cmd_handler()` on a dedicated workqueue every 5 ms.
- Risks/study notes: cleanup loops in `epf_ntb_free_peer_mem()`, `epf_ntb_db_mw_bar_clear()`, and related helpers stop at `bar < BAR_MW4`, so BAR_MW4 is not cleared/freed; `COMMAND_CONFIGURE_MW` trusts `argument` as MW index with no explicit bounds check beyond array/bar use; MSI-X path depends on live reads of the in-memory MSI-X table and EPC alignment rules, so controller feature mismatches are a key study point.
