# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/Kconfig

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/Kconfig`
Purpose: wl1251-specific Kconfig definitions for core driver and transport frontends.

Important symbols/configuration: `WL1251` depends on `MAC80211` and selects `FW_LOADER` and `CRC7`; `WL1251_SPI` depends on `WL1251 && SPI_MASTER`; `WL1251_SDIO` depends on `WL1251 && MMC`; module names are documented as `wl1251`, `wl1251_spi`, and `wl1251_sdio`.

Dependencies: mac80211 plus bus-specific kernel subsystems.

Integration role: exposes the core chipset driver and its SPI/SDIO transport variants to kernel configuration.

Risks: transport drivers are separately selectable, so build/runtime expectations depend on picking the matching bus backend.

Study notes: the split implies a shared core with bus-specific shims, which matches the `Makefile` object layout.
