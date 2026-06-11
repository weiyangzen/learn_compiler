# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-dwcmshc.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-dwcmshc.c`
Purpose: platform SDHCI driver for Synopsys DesignWare Mobile Storage Host Controller, with a large amount of SoC-specific glue for Rockchip, T-Head, Sophgo, Eswin, Canaan, HPE, BlueField-3, and generic DWCMSHC variants.

Important symbols/configuration:
- `struct dwcmshc_priv` carries shared controller state: core/bus/aux clocks, vendor area offsets, SoC-private data, PHY delay line, and flags like `FLAG_IO_FIXED_1V8`.
- `struct dwcmshc_pltfm_data` and SoC wrappers (`rockchip_pltfm_data`, `k230_pltfm_data`) define per-compatible `sdhci_ops`, init hooks, post-init hooks, and optional CQHCI ops.
- Many register/mask definitions map vendor areas, PHY/DLL blocks, and SoC-specific knobs; `to_pltfm_data()` is central for downcasting shared private state to SoC-specific pdata.
- Shared quirks include 128MB ADMA boundary splitting (`dwcmshc_adma_write_desc`, `dwcmshc_set_tran_desc`), CMD reset interrupt cleanup (`dwcmshc_reset`), auto-CMD23 gating (`dwcmshc_check_auto_cmd23`), and CQE wiring (`dwcmshc_cqhci_init`).
- Matching is driven by `sdhci_dwcmshc_dt_ids[]` and optional ACPI IDs; per-compatible pdata selects clocks, resets, PHY tuning, CQE, HS400, and PM behavior.

Dependencies/integration:
- Built on `sdhci-pltfm`, `sdhci-cqhci`, and `cqhci`; integrates with MMC core via `mmc_host_ops` overrides for request, tuning, HS400 enhanced strobe, and voltage switching.
- Relies heavily on common kernel clock/reset/regmap/PM-runtime APIs and DT/ACPI properties (`supports-cqe`, `rockchip,txclk-tapnum`, `eswin,hsp-sp-csr`, `hpe,gxp-sysreg`, etc.).
- Probe flow: `sdhci_pltfm_init()` -> optional clocks -> `mmc_of_parse()` -> SoC `init()` -> optional v4 mode/CQE -> `sdhci_setup_host()` -> `__sdhci_add_host()`.

Risks:
- This file is register-order sensitive; many paths assume exact reset/clock/PHY sequencing and can fail subtly if reordered.
- Several SoC tuning routines are ad hoc search algorithms (`cv18xx`, `eic7700`, `th1520`, `rk35xx`) with hardcoded bounds/timeouts; regressions are likely if shared helpers are “simplified”.
- CQE and runtime PM interact with controller-specific reset/clock quirks; missed interrupt clearing or clock gating can leave hardware wedged.
- Some code paths branch on `caps2` to infer SD vs eMMC; capability setup bugs would misconfigure PHY or signaling.

Study notes:
- Read by layers: common helpers first, then one SoC family at a time, then pdata tables, then probe/remove/PM.
- Rockchip paths are the densest: clock programming, DLL setup, CQE differences, and revision-specific HS400 behavior.
- The pdata tables near the bottom are the best map from DT compatible to actual behavior.
