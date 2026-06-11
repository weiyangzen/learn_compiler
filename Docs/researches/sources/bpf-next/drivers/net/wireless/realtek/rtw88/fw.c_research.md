# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.c

Source group: `group-002881-c147f042eda8`
Grouped report: `Docs/researches/groups/group-002881-c147f042eda8_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/fw.c`
- Purpose: central firmware control path: C2H/H2C messaging, reserved-page construction/download, scan offload, WoW/NLO helpers, FIFO dumping, adaptivity control, and assorted firmware feature integrations.
- C2H handling: `rtw_fw_c2h_cmd_rx_irqsafe()` fast-paths a few interrupt-safe events (`BT_MP_INFO`, `WLAN_RFON`, `SCAN_RESULT`) and queues the rest; `rtw_fw_c2h_cmd_handle()` processes queued commands under `rtwdev->mutex`, dispatching BT/coex, beacon filter, RA report, adaptivity, HALMAC ext events, and scan notifications.
- H2C sending: two paths exist. Register mailboxes use `rtw_fw_send_h2c_command_register()` / `rtw_fw_send_h2c_command()` and poll `REG_HMETFR`; packetized offload H2Cs use `rtw_fw_send_h2c_packet()` with sequence numbering and `rtw_hci_write_data_h2c()`.
- Reserved pages: code builds per-vif `struct rtw_rsvd_page` lists, materializes beacon/NULL/probe/NLO/channel/LPS payloads, optionally prepends TX descriptors, packs them page-aligned into a single buffer, downloads it to firmware, then re-downloads the beacon so its TX descriptor is correct. This is a major integration point with power-save, WoW, scan offload, and beaconing.
- Scan offload: `rtw_hw_scan_start()` snapshots scan context and prepares MAC state; probe requests are synthesized per SSID/band, written into reserved firmware pages, channel lists are serialized into compact firmware format, and `rtw_fw_set_scan_offload()` programs the offload H2C. Completion/abort/channel-switch notifications flow back through C2H handlers.
- WoW/power/coex helpers: includes keepalive, disconnect decision, WoWLAN, AOAC, remote wake, NLO info, BT query/control, RSSI/RA/WL-phy updates, default-port config, adaptivity H2C, and channel-info notifications.
- FIFO access: `rtw_fw_dump_fifo()` validates alignment/support/range, then reads firmware FIFOs page-by-page through packet-buffer debug registers. Debugfs reserved-page dumping in `debug.c` depends on this.
- Dependencies: broad coupling to `main.h`, `tx.h`, `sec.h`, `coex.h`, `ps.h`, `phy.h`, `mac.h`, `wow.h`, mac80211 skb builders, cfg80211 bitrate helpers, and HCI register/H2C write hooks.
- Risks: many flows assume `rtwdev->mutex` is held (`lockdep_assert_held` in send/write helpers); reserved-page sizing/page accounting is easy to break and firmware-layout dependent; first reserved page must be beacon or dummy; scan offload and NLO rely on reserved-page locations staying consistent; several firmware commands silently no-op if feature bits are absent.
- Study notes: the file has three main subsystems worth tracing separately: C2H dispatch, reserved-page lifecycle, and scan offload. `fw.h` supplies the wire-format macros that make the byte packing readable.
