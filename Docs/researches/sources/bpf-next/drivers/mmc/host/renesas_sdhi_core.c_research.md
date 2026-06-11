# Research: sources/bpf-next/drivers/mmc/host/renesas_sdhi_core.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_core.c`
- Purpose: common Renesas SDHI core atop the `tmio_mmc` framework, covering clocks, voltage switching, tuning/SCC logic, HS400 handling, reset/context operations, optional internal VQMMC regulator exposure, and common probe/remove/PM helpers.
- Important symbols/configuration: version constants distinguish Gen2/Gen3 hardware; many helpers pivot on `tmio_mmc` hooks (`set_clock`, `write16_hook`, `execute_tuning`, `check_retune`, `fixup_request`). SCC register definitions drive SDR104/HS200/HS400 tuning and retune correction. `renesas_sdhi_probe()` merges platform data, OF data, and quirks into a configured `tmio_mmc_host`.
- Dependencies/integration: tmio MMC core is central. Also uses clocks (`clk`, optional `clkh` and `cd`), pinctrl for 1.8V states, reset controller, regulator framework, PM domains/runtime PM, and MMC retuning APIs.
- Risks: behavior varies heavily by SoC version and quirks. Tuning code duplicates taps across two passes and chooses the center of the longest valid run; mistakes in tap tables or quirk selection directly affect high-speed reliability. The internal `vqmmc-regulator` child-node path means controller registers can act as a software regulator provider. Reset/preserve semantics depend on external runtime PM/reset ordering.
- Study notes: break the file into themes: clock selection, SCC/tuning, HS400 adjustments, request-time SCC error checking, then probe wiring into `tmio_mmc`. The tuning logic is the most distinctive and hardware-specific part.
