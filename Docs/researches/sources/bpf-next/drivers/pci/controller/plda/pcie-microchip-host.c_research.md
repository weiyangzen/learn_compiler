# Research: sources/bpf-next/drivers/pci/controller/plda/pcie-microchip-host.c

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/pcie-microchip-host.c`
- Purpose: Microchip MPFS/Microchip AXI PCIe host driver built on the generic PLDA root-port framework, with additional controller-local event sources and inbound ATR programming.
- Important symbols: `struct mc_pcie` embeds `struct plda_pcie_rp`; `mc_platform_init()` is the ECAM `init` callback and hands control to PLDA helpers; `mc_get_events()` merges PCIe event, SEC ECC, DED ECC, and local PLDA-status bits into one synthetic event bitmap.
- Event integration: `event_descs[]`, `event_cause[]`, and the mapping tables define a vendor-specific event namespace layered on top of PLDA’s generic event domain. `mc_event_irq_chip` overrides ACK/mask/unmask semantics per event register block.
- Dependencies/integration: depends on `pci_host_common_probe()`, `pcie-plda.h`, and `pci-host-common.h`; supports both modern split `bridge`/`ctrl` resources and a legacy combined `apb` resource layout; config window uses custom `mc_ecam_ops`.
- Risks: global `static struct mc_pcie *port;` makes the driver effectively single-instance and would be problematic for multiple controllers; event numbering is dense and partly derived from PLDA constants, so off-by-one mistakes are easy when extending it.
- Study notes: inbound DMA mapping policy is highly platform-specific, especially the `dma-noncoherent` two-window bounce configuration and default `SZ_4G` fallback when no DMA ranges exist.
