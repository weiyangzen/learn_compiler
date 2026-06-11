# Research: sources/bpf-next/drivers/pci/controller/pcie-rockchip-ep.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip-ep.c`
- Purpose: Rockchip PCIe endpoint controller driver implementing EPC operations, BAR programming, outbound ATU management, MSI/INTx generation, link-training control, and PERST#-driven link state transitions.
- Important symbols/configuration: `struct rockchip_pcie_ep` extends common `rockchip_pcie` with outbound region bookkeeping, a reserved outbound region for MSI/INTx writes, PERST# state, and delayed work for link training. BAR setup uses `ROCKCHIP_PCIE_CORE_EP_FUNC_BAR_CFG{0,1}` plus inbound BAR address registers. `rockchip_pcie_ep_hide_broken_msix_cap()` edits capability chaining to suppress unusable MSI-X exposure.
- Dependencies: Shared `pcie-rockchip.h` and common helpers from `pcie-rockchip.c`, endpoint controller core, GPIO IRQ handling for PERST#, delayed work, DT properties `rockchip,max-outbound-regions` and `max-functions`.
- Integration role: Creates a PCI EPC, initializes endpoint-visible memory windows, powers/initializes common Rockchip PCIe hardware in EP mode, then notifies EP functions via `pci_epc_init_notify()`.
- Risks: Outbound mappings are tied to 1 MiB regions by `rockchip_ob_region(addr)`, so overlapping or misaligned EP mappings can easily collide. MSI sending dynamically reprograms the special IRQ outbound region when the target function/address changes, so concurrent MSI traffic from multiple functions would be sensitive. INTx toggling uses a fixed 1 ms delay justified only by vague TRM guidance.
- Study notes: The PERST#/link-training state machine is central: `start` may only enable training, while actual link-up notification comes later via GPIO or delayed polling.
