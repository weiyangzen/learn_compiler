# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.c

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_pci_func.c`
- Purpose: PCI bus glue for device discovery, BAR mapping, IRQ-vector allocation, probe/remove/shutdown, and PM suspend/resume.
- Important symbols/config: `aq_pci_tbl` device IDs; `hw_atl_boards[]` maps `(device, revision)` to `aq_hw_ops` and `aq_hw_caps`; `aq_pci_probe_get_hw_by_id`; `aq_pci_probe`; `aq_pci_func_alloc_irq` / `aq_pci_func_free_irqs`; PM helpers `aq_suspend_common` and `atl_resume_common`.
- Dependencies/integration: creates the `net_device`/`aq_nic_s`, selects A0/B0/ATL2 hardware backends, requests PCI resources, maps MMIO, allocates IRQ vectors, then hands control to NIC-layer init/register paths.
- Risks/study notes: BAR scan only looks through BARs `0..3`; IRQ free logic uses a 32-bit `msix_entry_mask`; probe allocates an extra IRQ for PTP plus service IRQs before `aq_nic_cfg_start`; suspend/resume depends on `aq_nic_stop/deinit/init/start` sequencing staying symmetric.
