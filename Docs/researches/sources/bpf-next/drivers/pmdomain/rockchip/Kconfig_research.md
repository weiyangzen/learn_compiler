# Research: sources/bpf-next/drivers/pmdomain/rockchip/Kconfig

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/rockchip/Kconfig`
Purpose: enables the Rockchip generic PM-domain driver. Important symbols/configuration: `CONFIG_ROCKCHIP_PM_DOMAINS` depends on `PM`, `HAVE_ARM_SMCCC_DISCOVERY`, `REGULATOR`, defaults on `ARCH_ROCKCHIP`, and selects `PM_GENERIC_DOMAINS`. Dependencies/integration: controls compilation of `pm-domains.o`. Risks/study notes: the SMCCC dependency reflects firmware coordination in the driver, not just basic MMIO control.
