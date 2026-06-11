# Research: sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-host.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-host.c`
- Purpose: Mobiveil PCIe root-port host-side bring-up, config-space mapping, INTx/MSI interrupt handling, DT parsing, and final `pci_host_probe()` handoff.
- Important symbols: `mobiveil_pcie_map_bus()` selects RC config space vs endpoint config window and programs `PAB_AXI_AMAP_PEX_WIN_L(WIN_NUM_0)` for downstream config access; `mobiveil_host_init()` enables PIO paths, sets bus numbers, configures inbound/outbound windows, and fixes bridge class code; `mobiveil_pcie_isr()` demuxes shared INTx/MSI status and drains MSI FIFO.
- Dependencies: Heavily depends on register helpers/macros and window programming from `pcie-mobiveil.h` / `pcie-mobiveil.c`; uses Linux PCI host bridge, irqdomain, chained IRQ, and MSI parent-domain infrastructure.
- Integration role: Central host-controller logic used by the platform probe file; fills `bridge->sysdata`/`bridge->ops`, initializes interrupt domains, brings link up via `mobiveil_bringup_link()`, then exposes the root bus.
- Risks: Config access assumes serialized page/window programming (“relies on `pci_lock`”); MSI handling trusts `msi_data` as domain hwirq without range validation here; INTx clear/mask logic is register-race sensitive and protected only for mask register updates; DT window-count defaults silently to `MAX_PIO_WINDOWS`.
- Study notes: Follow call chain `mobiveil_pcie_host_probe()` -> `mobiveil_host_init()` -> `mobiveil_pcie_interrupt_init()` -> `pci_host_probe()`. For interrupts, compare INTx domain (`bit + 1` mapping) vs MSI domain (`msi_data` direct mapping).
