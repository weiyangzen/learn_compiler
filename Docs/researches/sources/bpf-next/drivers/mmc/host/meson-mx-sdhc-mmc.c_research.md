# Research: sources/bpf-next/drivers/mmc/host/meson-mx-sdhc-mmc.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/meson-mx-sdhc-mmc.c`
- Purpose: Meson6/8/8b/8m2 SDHC host driver using regmap, platform-specific PDMA programming, and threaded IRQ completion with runtime-configured clocks from the companion clock-controller helper.
- Important symbols: `struct meson_mx_sdhc_host` stores active request/command/error state, regmap, pclk, SD clock plus four bulk clocks, and platform hooks in `struct meson_mx_sdhc_data`; per-SoC hooks customize init, PDMA setup, pre-send waits, and whether hardware auto-flushes all commands.
- Configuration behavior: command launch is built in `meson_mx_sdhc_start_cmd()`, which sets IRQ masks, pack length, total packs, PDMA address, and manual-stop mode for multi-block `CMD53`; tuning scans RX clock phase windows and selects the midpoint of the best valid range.
- Dependencies: regmap MMIO, CCF clocks exported by `meson-mx-sdhc-clkc.c`, regulators, DMA mapping, MMC core tuning/busy APIs, DT match data, and threaded IRQs.
- Integration role: probe initializes hardware, registers the internal clock controller, enables pclk, sets host limits/capabilities, and exposes normal MMC ops with execute-tuning support.
- Risks/study notes: all DMA use assumes a single SG entry’s DMA address is sufficient for the command path (`MESON_SDHC_ADDR` gets only `sg_dma_address(cmd->data->sg)`), so the exposed limits/usage pattern matter. Error recovery resets the controller on some command failures and always clears FIFOs after data transfers, mirroring vendor behavior rather than an obviously documented hardware requirement.
