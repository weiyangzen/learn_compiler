# Research: sources/bpf-next/drivers/mmc/host/sdhci-sprd.c

Source group: `group-002324-d38125077c6b`
Grouped report: `Docs/researches/groups/group-002324-d38125077c6b_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-sprd.c`
- Purpose: Spreadtrum/Unisoc platform SDHCI driver with custom register access rules, PHY DLL management, timing-delay tuning, regulator-based voltage switching, hardware queue support, and runtime PM.
- Important symbols/configuration: `struct sdhci_sprd_host` stores clocks, pinctrl states, base rate, backed-up flags, and per-timing PHY delays; overridden accessors mask unsupported registers and preserve vendor-only `SDHCI_HW_RESET_CARD`; `sdhci_sprd_set_clock()` manages divider programming and optional PHY DLL enable above 52 MHz; `sdhci_sprd_tuning()` scans 0..255 delay values to find the widest valid window for SD HS command/data tuning; `sdhci_sprd_request[_atomic]()` selectively disables Auto-CMD23 when ARGUMENT2 stuff bits would be incompatible.
- Dependencies/integration: built on `sdhci-pltfm`, MMC HSQ (`mmc_hsq.h`), regulators, pinctrl, DT phy-delay properties, and runtime PM; overrides many `mmc_host_ops` beyond standard `sdhci_ops`.
- Risks: vendor semantics diverge from SDHCI spec in reset and register writability, making generic helpers unsafe unless wrapped; tuning depends on DT-provided delay bytes and custom DLL state; voltage switching is split between regulator control and pinctrl state changes, then followed by controller reset.
- Study notes: this file is best read in three layers: register accessor quirks, clock/DLL/PHY timing control, then MMC request-path changes (`request`, `request_atomic`, HSQ, tuning hooks).
