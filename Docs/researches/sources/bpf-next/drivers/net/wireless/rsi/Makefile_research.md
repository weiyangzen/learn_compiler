# Research: sources/bpf-next/drivers/net/wireless/rsi/Makefile

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/Makefile`
- Purpose: build composition for the RSI driver family.
- Important configuration: `rsi_91x` core module is composed from main/core/mac80211/mgmt/hal/ps objects, with conditional inclusion of coexistence and debugfs objects; separate `rsi_usb` and `rsi_sdio` bus modules wrap their bus-specific sources.
- Dependencies: driven by `CONFIG_RSI_91X`, `CONFIG_RSI_SDIO`, `CONFIG_RSI_USB`, `CONFIG_RSI_COEX`, `CONFIG_RSI_DEBUGFS`.
- Integration role: maps the Kconfig matrix into actual object linkage, splitting common logic from bus transport modules.
- Study notes: the bus objects depend on the common `rsi_91x` object rather than replacing it; coexistence/debugfs are built into the common core.
