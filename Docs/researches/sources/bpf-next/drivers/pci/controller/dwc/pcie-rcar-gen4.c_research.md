# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-rcar-gen4.c

Source group: `group-002948-617acbd25530`
Grouped report: `Docs/researches/groups/group-002948-617acbd25530_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-rcar-gen4.c`
- Purpose: Renesas R-Car Gen4 DesignWare dual-mode driver supporting both RC and EP modes, with special PHY-firmware download support for some SoCs.
- Important symbols/configuration: `struct rcar_gen4_pcie` wraps `struct dw_pcie` plus Renesas app/PHY bases. `struct rcar_gen4_pcie_drvdata` selects mode and LTSSM/common-init callbacks. RC/EP split happens through `rcar_gen4_add_dw_pcie_*()`. EP features include per-function DBI/DBI2 offsets and resizable/fixed BAR constraints.
- Dependencies: Uses DWC RC/EP helpers, runtime PM, firmware loading (`request_firmware` for `rcar_gen4_pcie.bin`), reset/clock frameworks, and optional per-SoC LTSSM control callbacks. PHY firmware logic writes raw DBI/PHY offsets from datasheet-defined sequences.
- Integration role: Probe allocates common state, maps `phy` and `app` resources, enables runtime PM, then dispatches by compatible-selected mode. Common init enables core clocks, asserts/deasserts core reset, sets device mode and bifurcation, and applies SoC-specific common tweaks. RC path disables unused BARs, enables MSI signaling, and starts DWC host init; EP path pre-inits hardware before `dw_pcie_ep_init()` and sends EPC notify after register init.
- Risks: Firmware download path relies on undocumented “magical” PHY offsets and retry loops; failures there are fatal for applicable SoCs. `rcar_gen4_pcie_ep_raise_irq()` has an unreachable trailing `return 0`, harmless but dead code. Endpoint pre-init returns `void`, so failure in `rcar_gen4_pcie_common_init()` only silently aborts later expectations.
- Study notes: This file is useful for studying a clean dual-mode split on top of DWC. The PHY firmware download helpers are the most hardware-specific and least self-describing part.
