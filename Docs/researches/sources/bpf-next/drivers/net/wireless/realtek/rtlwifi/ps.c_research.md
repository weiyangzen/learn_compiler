# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/ps.c`
- Purpose: power-save control across IPS, LPS, software RF sleep, firmware LPS, and P2P notice-of-absence/offload handling.
- Important symbols/configuration: NIC on/off helpers `rtl_ps_enable_nic()` / `rtl_ps_disable_nic()`; RF state transition gate `rtl_ps_set_rf_state()`; IPS entry/exit `rtl_ips_nic_off/on()` and worker; LPS control `rtl_lps_enter/leave/set_psmode()`; software LPS beacon parsing and wake/sleep work; P2P power-save parsers `rtl_p2p_noa_ie()`, `rtl_p2p_action_ie()`, and command sender `rtl_p2p_ps_cmd()`.
- Dependencies: `rtl_priv` power-save state (`rtl_ps_ctl`), cfg ops for firmware/HW register programming, PCI `intf_ops` for ASPM toggling, mac80211 beacon/TIM parsing helpers, and BT coexist notifications.
- Integration role: centralized policy engine deciding when the radio can power down, when firmware should enter PS, and how P2P beacons/actions change that policy.
- Risks: many early returns based on dynamic state make behavior mode-dependent and timing-sensitive; RF transitions are serialized with manual spinlock polling; P2P IE parsing walks raw management-frame bytes and assumes layout correctness.
- Study notes: separate three concepts while reading: IPS = idle radio off, FW LPS = firmware-managed doze while linked, SW LPS = driver-managed RF sleep between beacons.
