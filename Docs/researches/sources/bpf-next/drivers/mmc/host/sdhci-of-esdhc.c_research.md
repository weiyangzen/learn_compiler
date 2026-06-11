# Research: sources/bpf-next/drivers/mmc/host/sdhci-of-esdhc.c

Source group: `group-002323-f96ddd16c255`
Grouped report: `Docs/researches/groups/group-002323-f96ddd16c255_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-of-esdhc.c`
Purpose: OF driver for Freescale/NXP eSDHC controllers that are SDHCI-like but register-incompatible, with extensive fixups for endian, bit layout, timing/tuning errata, and SoC-specific clock limits.

Important symbols/configuration:
- `struct sdhci_esdhc` stores vendor/spec versions, quirk flags, effective peripheral clock, clock-fixup table, and divider ratio.
- The core abstraction is the read/write fixup layer: `esdhc_readl/w/b_fixup()` and `esdhc_writel/w/b_fixup()` translate between SDHCI expectations and eSDHC register layout/semantics.
- Endian-specific ops tables (`sdhci_esdhc_be_ops`, `sdhci_esdhc_le_ops`) swap accessors but share the same higher-level behavior.
- `esdhc_of_set_clock()` is a major control point: applies SoC clock caps, computes pre-divider/divider, handles HS400 DLL/tuning block setup, and records `div_ratio`.
- Tuning support includes hardware tuning, erratum detection, and a software tuning fallback (`esdhc_prepare_sw_tuning`, `esdhc_execute_sw_tuning`, `esdhc_execute_tuning`).

Dependencies/integration:
- Uses `sdhci-pltfm`, `sdhci-esdhc.h`, MMC core, `soc_device_match()`, OF compatible data, DMA mask setup, and optional SCFG syscon access for voltage switching.
- Probe wires `mmc_host_ops` for voltage switch, tuning, and HS400 preparation, then applies SoC/vendor quirks before `sdhci_add_host()`.

Risks:
- The register fixup layer is the entire correctness boundary; small bitfield mistakes corrupt standard SDHCI behavior globally.
- Tuning logic depends on SoC family errata tables and on `div_ratio`; bad clock programming can invalidate tuning assumptions.
- Several behaviors depend on vendor version thresholds (`VENDOR_V_22`, `VENDOR_V_23`); misdetected host version changes DMA, reset, clock, and timeout behavior.
- Suspend/resume restores only selected state and forces retune for non-mode-3 tuning; PM regressions are plausible.

Study notes:
- Understand this file as “SDHCI compatibility shims + SoC errata”.
- Start with the read/write fixups, then clocking, reset, voltage switching, and tuning.
- The `esdhc_clk_fixup` tables and `soc_device_attribute` arrays are the compact source of platform-specific policy.
