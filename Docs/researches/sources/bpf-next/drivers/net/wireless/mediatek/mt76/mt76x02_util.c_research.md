# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_util.c

Source group: `group-002837-ced114462dae`
Grouped report: `Docs/researches/groups/group-002837-ced114462dae_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x02_util.c`
Purpose: common device setup and mac80211-facing helper logic for rates, interface combinations, LED control, filters, WCID/VIF setup, AMPDU actions, key programming, QoS config, scanning, and BSS changes. Important symbols: `mt76x02_rates`, `mt76x02_init_device`, `mt76x02_add_interface`, `mt76x02_set_key`, `mt76x02_bss_info_changed`, `mt76x02_config_mac_addr_list`. Dependencies/integration: this is the policy layer tying shared MAC/PHY helpers to mac80211 capabilities and per-bus limits; USB and MMIO both call `mt76x02_init_device`. Risks/study notes: key offload has multiple hardware caveats (USB AP GTK, MT76x0 multi-VIF GTK, mesh/IBSS GTK), station-mode BSSID indices are shifted by 8 to exploit AP-client hardware behavior, and interface address derivation assumes a specific bit-twiddled MAC pool.
