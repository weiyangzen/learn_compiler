# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/Makefile

Source group: `group-002858-7d9cb47c08cc`
Grouped report: `Docs/researches/groups/group-002858-7d9cb47c08cc_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/Makefile`
- Purpose: build recipe for the `rtlwifi` Bluetooth coexistence submodule.
- Important configuration: `btcoexist-objs` aggregates chipset/antenna-specific coexistence algorithms (`halbtc8192e2ant`, `halbtc8723b1ant`, `halbtc8723b2ant`, `halbtc8821a1ant`, `halbtc8821a2ant`) plus shared `halbtcoutsrc` and `rtl_btc`.
- Integration role: compiled only when `CONFIG_RTLBTCOEXIST` is enabled by Kconfig-selected chip families.
- Risks: coexistence logic is split per chip and antenna topology, so the active implementation depends on both build config and runtime chip matching.
- Study notes: `halbtcoutsrc` is likely the common façade; the `*1ant/*2ant` files are the policy specializations.
