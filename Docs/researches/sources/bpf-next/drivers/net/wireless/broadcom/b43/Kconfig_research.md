# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/Kconfig

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/Kconfig`
- **Purpose:** Configuration surface for the `b43` mac80211 driver.
- **Important symbols/config:** Main symbol `B43` depends on `BCMA_POSSIBLE || SSB_POSSIBLE`, `MAC80211`, and `HAS_DMA`; selectable bus modes are split through `B43_BCMA` / `B43_SSB` and the bus choice. PHY feature toggles include `B43_PHY_G/N/LP/HT/LCN/AC`; optional facilities include `B43_SDIO`, `B43_LEDS`, `B43_HWRNG`, and `B43_DEBUG`.
- **Integration role:** Drives compilation units in `b43/Makefile` and feature guards in headers/sources.
- **Dependencies:** Selects `FW_LOADER`, `CORDIC`, and conditionally `BCMA`, `SSB`, `SSB_PCIHOST`, `SSB_DRIVER_PCICORE`, `SSB_SDIOHOST`.
- **Risks:** Some PHYs are marked `BROKEN` with explicit crash warnings (`LCN`, `AC`); build-time feature matrix is large, so behavior differs materially by config and bus.
- **Study notes:** This file explains why many source files are heavily `#ifdef`-guarded and why `b43` abstracts BCMA vs SSB.
