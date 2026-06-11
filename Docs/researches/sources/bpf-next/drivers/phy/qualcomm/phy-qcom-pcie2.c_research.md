# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-pcie2.c

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-pcie2.c`
- Purpose: simple Qualcomm PCIe 2.0 PHY driver with one PHY instance plus a fixed-rate 250 MHz pipe clock provider.
- Important symbols: `qcom_phy` stores MMIO, two regulators (`vdda-vp`, `vdda-vph`), `phy_reset`, `pipe_reset`, and `pipe_clk`; `qcom_pcie2_ops` splits `.init/.exit` from `.power_on/.power_off`.
- Power-on sequence: programs refclk source, SSP enable, asserts/deasserts software reset, writes amplitude/de-emphasis/Rx EQ/termination settings, deasserts pipe reset, sets/enables `pipe_clk`, then polls `PCIE20_PARF_PHY_STTS`.
- Dependencies/integration: regulator bulk API, two named resets, pipe clock consumer plus exported fixed-rate source via `clock-output-names`, and standard PHY provider registration.
- Risks: `readl_poll_timeout(..., 1000, 10)` has suspicious argument ordering and may make the timeout effectively immediate; `clk_set_rate()` return value is ignored; tuning values are all hard-coded magic numbers with no variant abstraction.
- Study notes: unlike the QMP PCIe drivers, this driver directly edits PARF/PCS registers in code rather than using large init tables.
