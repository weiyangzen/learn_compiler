# Research: sources/bpf-next/drivers/pmdomain/sunxi/Kconfig

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/sunxi/Kconfig`
Purpose: build-time options for three Allwinner power-domain drivers. Important symbols/configuration: `SUN20I_PPU`, `SUN50I_H6_PRCM_PPU`, and `SUN55I_PCK600`, each depending on `PM` and `ARCH_SUNXI || COMPILE_TEST`, with `PM_GENERIC_DOMAINS` selected where needed. Dependencies/integration: each option maps to a separate object in the Makefile. Risks/study notes: only `SUN20I_PPU` source is present in this subset, but the Kconfig shows the directory is multi-driver.
