# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac.c

Source group: `group-002894-1442fe7db71b`
Grouped report: `Docs/researches/groups/group-002894-1442fe7db71b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/mac.c`
This file is the AX-generation MAC control core for the `rtw89` driver. It owns low-level register programming and firmware coordination for power sequencing, DMAC/CMAC bring-up, DLE/HFC buffer layout, error/SER handling, MAC port/vif setup, scan/WoW/C2H event handling, coexistence, beamforming control, and a large `rtw89_mac_gen_ax` vtable that binds AX-specific implementations into the rest of the driver.

Important symbols/configuration:
- `rtw89_mac_gen_ax` is the integration hub: it exposes AX-specific callbacks for init, power, DLE/HFC, firmware download helpers, scan offload, WoW, error dumping, xtal SI, beamforming, etc.
- `rtw89_mac_size` is a large static configuration table for WDE/PLE page sizes, quota presets, reserved areas, and DLE inputs across chip/interface/QTA modes; `get_dle_mem_cfg()` and `rtw89_mac_get_dle_rsvd_qt_cfg()` turn that data into runtime `dle_info`.
- `rtw89_mac_mem_base_addrs_ax[]` plus `rtw89_mac_mem_read()/write()` implement indirect memory access for MAC sub-blocks such as AXIDMA, CAMs, CPU local memory, and FIFO regions.
- Power and firmware state flow is centered on `rtw89_mac_pwr_on()/off()`, `rtw89_mac_preinit()`, `rtw89_mac_partial_init()`, `rtw89_mac_init()`, `rtw89_mac_enable_cpu_ax()`, and `rtw89_mac_get/set_err_status()`.
- Queue/buffer control is handled by `rtw89_mac_dle_init()`, `rtw89_mac_hfc_init()`, quota helpers (`wde_quota_cfg_ax()`, `ple_quota_cfg_ax()`), CPU-IO helpers, and empty checks (`mac_is_txq_empty_ax()`, `dle_is_txq_empty()`).
- VIF/port behavior is configured through the `rtw89_port_base_ax` register map and `rtw89_mac_port_*` helpers, then consumed by `rtw89_mac_vif_init()/deinit()/port_update()`.

Dependencies and integration role:
- The file depends heavily on chip descriptors (`rtwdev->chip`, `mac_def`, `page_regs`, `imr_info`, `ops`) and HCI hooks (`rtwdev->hci.ops`) rather than hardcoding everything, so it acts as the MAC-side executor for chip-specific policy defined elsewhere.
- It is tightly coupled to firmware messaging: many flows use H2C/C2H register mailboxes or firmware offload completions (`rtw89_fw_msg_reg`, scan offload, packet offload, MCC/MRC, WoW AOAC, beacon filter reports, tx reports).
- It bridges MAC hardware state with mac80211-facing objects (`rtw89_vif_link`, `rtw89_sta_link`, `ieee80211_bss_conf`, `cfg80211_bss`) for beaconing, TSF sync, scan transitions, PS notifications, and HE/EHT capability-derived configuration.

Risks and sharp edges:
- A large amount of behavior is chip-ID gated (`RTL8852A/B/C/BT`, `RTL8922A`) and interface gated (`PCIE/USB/SDIO`); incorrect capability tables or new chip variants can silently break init or diagnostics.
- Many paths depend on poll loops (`read_poll_timeout*`) against hardware/firmware state. Failures often leave partial initialization or recovery states, especially around power, DLE ready checks, LTE/XTAL access, CPU enablement, and RPWM/CPWM power transitions.
- Buffer/quota math is fragile: `dle_used_size()` vs `dle_expected_used_size()`, QTA mode selection, reserved quota offsets, and RX quota resizing for WoW all assume static table correctness.
- Several operations intentionally behave differently when firmware is ready vs not ready (`rtw89_set_hw_sch_tx_en`, SER handling, packet drop, CPU-IO RX), so sequencing bugs can produce hard-to-debug mismatches.
- Some handlers are intentionally empty (`macid_pause`, `bcn_cnt`, `bcn_resend`) or only log/complete waiters, indicating the file is also a dispatch surface whose behavior depends on higher layers not shown here.

Study notes:
- Read the file as layered subsystems: power/firmware, DLE/HFC, TRX init, VIF/port config, C2H handlers, coexistence/beamforming.
- The `rtw89_mac_gen_ax` initializer is the quickest map of what the rest of the driver expects from this file.
- For debugging runtime issues, the most relevant entry points are `rtw89_mac_init()`, `rtw89_mac_dle_init()`, `rtw89_mac_get_err_status()`, `rtw89_mac_c2h_handle()`, and `rtw89_mac_port_update()`.
- For chip bring-up or new-variant work, the table/config sections (`rtw89_mac_size`, quota/page helpers, IMR enable flows, chip-ID branches) are the highest-risk areas.
