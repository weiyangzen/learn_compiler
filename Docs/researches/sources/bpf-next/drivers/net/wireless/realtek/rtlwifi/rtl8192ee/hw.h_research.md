# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.h

Source group: `group-002870-09b82094e470`
Grouped report: `Docs/researches/groups/group-002870-09b82094e470_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.h`
- Purpose: exported hardware-operation surface for the 8192EE subdriver.
- Important symbols: declares init/shutdown (`rtl92ee_hw_init`, `rtl92ee_card_disable`), register dispatch (`rtl92ee_get_hw_reg`, `rtl92ee_set_hw_reg`), interrupt control, network/beacon/QoS helpers, security/key hooks, BT hooks, suspend/resume stubs, promiscuous-destination toggle, and the firmware clock-off timer callback.
- Dependencies: depends on core rtlwifi/mac80211 types such as `struct ieee80211_hw`, `struct ieee80211_sta`, `struct rtl_int`, `enum nl80211_iftype`, `enum rtl_led_pin`, and `enum led_ctl_mode`.
- Integration role: serves as the ABI between this chip-specific implementation and the wider rtlwifi driver tables that bind function pointers.
- Risks: interface is broad but undocumented; many functions accept raw `u8 *val` payloads, so caller/callee type agreement is implicit and easy to misuse.
- Study notes: use this header as the index for `hw.c`; almost every major runtime transition exposed here maps to a sizable switch case or helper chain in that file.
