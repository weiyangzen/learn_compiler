# Research: sources/bpf-next/drivers/phy/ti/phy-ti-pipe3.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-ti-pipe3.c`
- Purpose: TI PIPE3 PHY driver for USB3, SATA, and PCIe; it programs DPLL parameters, RX calibration/tuning, and power-control bits, with different data tables per protocol.
- Key symbols: `struct ti_pipe3`, DPLL maps `dpll_map_usb[]` / `dpll_map_sata[]`, protocol `pipe3_data`, `ti_pipe3_dpll_program()`, `ti_pipe3_calibrate()`, `ti_pipe3_init()/exit()`, and syscon discovery in `ti_pipe3_get_sysctrl()`.
- Dependencies/integration/risk: depends on named MMIO regions (`pll_ctrl`, `phy_rx`, `phy_tx`), clocks (`refclk`, `wkupclk`, `sysclk`, PCIe-only helper clocks), syscon phandles for power/PCS/pllreset, runtime PM, and optional control-module fallback. Risks are protocol-specific sequencing subtleties, hard-coded tuning values from TRMs, SATA errata handling that intentionally leaves refclk on and may skip DPLL idle, and PCIe calibration only after power-on.
