# Research: sources/bpf-next/drivers/net/wireless/rsi/Kconfig

Source group: `group-002909-46c8a525ece0`
Grouped report: `Docs/researches/groups/group-002909-46c8a525ece0_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/Kconfig`
- Purpose: Kconfig menu for Redpine/RSI wireless drivers.
- Important configuration: top-level vendor gate `WLAN_VENDOR_RSI`; main driver `RSI_91X`; optional `RSI_DEBUGFS`; bus backends `RSI_SDIO` and `RSI_USB`; coexistence option `RSI_COEX` with BT dependency and module/built-in constraint.
- Dependencies: requires `MAC80211` for the main driver; SDIO depends on `MMC`; USB depends on `USB`; coexistence depends on `BT`.
- Integration role: controls which compilation units from the RSI subtree are built and whether BT coexistence/debugfs code is included.
- Risks/study notes: `RSI_91X` help text says “1x1 devices”; `RSI_COEX` uses `select BT_HCIRSI if RSI_COEX`; the `!(BT=m && RSI_91X=y)` constraint prevents an invalid built-in/module combination.
