# Research: sources/bpf-next/drivers/pci/controller/pcie-rockchip.h

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip.h`
- Purpose: Common Rockchip PCIe register/bit definitions, address-translation constants, resource/reset naming, controller state struct, inline MMIO helpers, and exported helper prototypes.
- Important symbols/configuration: Defines client, core-control, RC/EP config, inbound/outbound ATU, MSI/MSI-X capability, and message-routing registers. `struct rockchip_pcie` centralizes APB/AXI bases, PHYs, reset arrays, regulator handles, PERST GPIO, lane info, IRQ domain, message region, RC/EP mode, and endpoint memory resource. Reset name arrays `rockchip_pci_pm_rsts[]` and `rockchip_pci_core_rsts[]` form the ABI for `devm_reset_control_bulk_get_exclusive()`.
- Dependencies: Linux clk/reset/regulator/PCI headers and hw bitfield helpers.
- Integration role: Shared contract between `pcie-rockchip.c`, `pcie-rockchip-host.c`, and `pcie-rockchip-ep.c`.
- Risks: The header defines `ROCKCHIP_PCIE_AT_MIN_NUM_BITS`, `ROCKCHIP_PCIE_AT_MAX_NUM_BITS`, and `ROCKCHIP_PCIE_AT_SIZE_ALIGN` twice, which is harmless if identical but noisy and easy to miss. Many ATU constants assume 1 MiB region sizing, which shapes both EP and RC address translation logic.
- Study notes: The `HWORD_SET_BIT`/`HWORD_CLR_BIT` macros explain the unusual write-mask semantics of `PCIE_CLIENT_CONFIG` and related client registers.
