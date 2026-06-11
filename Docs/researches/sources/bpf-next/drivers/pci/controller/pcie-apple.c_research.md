# Research: sources/bpf-next/drivers/pci/controller/pcie-apple.c

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-apple.c`
- Purpose: Apple SoC PCIe root-complex driver for ECAM-capable hardware. Most logic is not config-space emulation but controller bring-up, per-port IRQ handling, MSI setup, and RID-to-SID programming for IOMMU integration.
- Important symbols: `struct hw_info` abstracts T8103 vs T602x register layout differences; `struct apple_pcie` owns global MSI state and port list; `struct apple_pcie_port` owns per-port MMIO, PHY, IRQ domain, and SID map.
- MSI path: `apple_msi_init()` builds a parent MSI domain from DT `msi-ranges`; `apple_msi_domain_alloc/free()` allocate vectors from a bitmap; `apple_msi_compose_msg()` always targets `CONFIG_PCIE_APPLE_MSI_DOORBELL_ADDR`.
- Port bring-up: `apple_pcie_setup_port()` gets reset GPIO, maps port/PHY resources, enables app clock/refclk, applies PCIe timing delays around PERST#, waits for `PORT_STATUS_READY`, installs chained IRQ handling, probes usable RID/SID entries by write/readback, starts LTSSM, and waits briefly for link-up.
- Integration: `apple_pcie_enable_device()` and `apple_pcie_disable_device()` map/unmap requester IDs to stream IDs using `iommu-map`; `apple_pcie_get_port()` ties an enumerated device back to the physical root port by matching the upstream root port slot.
- Risks/study notes: `pcie->event` is global and reinitialized per port, so link-up waiting is serialized and only safe because port setup is done sequentially here. RID/SID capacity is discovered at runtime and may differ from the table’s guessed maximum. `BUILD_BUG_ON(upper_32_bits(DOORBELL_ADDR))` means the effective MSI doorbell must stay below 4GB for current port programming paths.
