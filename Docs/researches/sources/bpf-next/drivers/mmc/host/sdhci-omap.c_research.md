# Research: sources/bpf-next/drivers/mmc/host/sdhci-omap.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-omap.c`
Purpose: full-featured TI OMAP/AM/DRA SDHCI driver with OMAP-specific register block handling, voltage/PBIAS management, runtime PM context save/restore, iodelay pinctrl switching, and a custom DLL-based tuning algorithm.

Important symbols/configuration:
- `struct sdhci_omap_host` is large and stateful: regulator/pbias state, pinctrl states, wake IRQ, tuning state, SoC-specific register offset, and saved context (`con/hctl/sysctl/capa/ie/ise`).
- `struct sdhci_omap_data` provides per-compatible base offsets and flags like `SDHCI_OMAP_REQUIRE_IODELAY` and `SDHCI_OMAP_SPECIAL_RESET`.
- OMAP-specific accessors operate on the sideband register window, distinct from the SDHCI window adjusted by `host->ioaddr += offset`.
- Core customizations include voltage switching with PBIAS/VQMMC (`sdhci_omap_start_signal_voltage_switch`), custom clock/divisor programming, optional external DMA slave mode, special reset semantics, and busy/card-detect helpers.
- Tuning is highly custom: `sdhci_omap_execute_tuning()` scans DLL phase windows, incorporates CPU thermal zone temperature, avoids DCRC erratum issues, and works around single-point failures.

Dependencies/integration:
- Heavy integration with MMC core, regulators, pinctrl, runtime PM, thermal framework, OF IRQs, SoC matching, and wake IRQ handling.
- Probe sequence is substantial: parse DT, set fclk rate, enable runtime PM, patch capabilities from regulators, install `mmc_host_ops`, optionally switch to external DMA, configure iodelay pinctrl states, then `__sdhci_add_host()`.

Risks:
- This driver is sequencing-sensitive across power, voltage, clock, and pinctrl; PM or tuning changes can easily break only some SoCs/modes.
- Runtime suspend/resume relies on partial context save/restore plus PM-domain callbacks outside this file; debugging failures requires understanding both layers.
- Tuning behavior depends on thermal zone availability; missing `cpu_thermal` causes tuning failure for high-speed modes.
- The special reset path intentionally suppresses data reset during tuning; generic cleanup assumptions do not apply.

Study notes:
- Best read in four passes: register model/offsets, power-voltage-clock path, tuning path, then PM/context handling.
- `sdhci_omap_set_ios()` is the integration pivot tying bus mode, iodelay pinctrl, and generic SDHCI ios changes together.
