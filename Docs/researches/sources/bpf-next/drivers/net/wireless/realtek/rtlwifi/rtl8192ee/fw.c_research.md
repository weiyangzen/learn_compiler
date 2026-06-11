# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.c

Source group: `group-002869-60a6ed40fa8e`
Grouped report: `Docs/researches/groups/group-002869-60a6ed40fa8e_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/fw.c`
- Purpose: RTL8192EE firmware transport and firmware-command logic. It downloads firmware, serializes H2C commands, manages reserved-page packet templates, and sends power/P2P/media-status commands.
- Important symbols/config: `_rtl92ee_enable_fw_download()`, `_rtl92ee_write_fw()`, `_rtl92ee_fw_free_to_go()`, `rtl92ee_download_fw()`, `_rtl92ee_fill_h2c_command()`, `rtl92ee_fill_h2c_cmd()`, `rtl92ee_firmware_selfreset()`, `rtl92ee_set_fw_pwrmode_cmd()`, `rtl92ee_set_fw_rsvdpagepkt()`, `rtl92ee_set_p2p_ps_offload_cmd()`, `rtl92ee_c2h_ra_report_handler()`. `reserved_page_packet` is a static 1 KiB frame template block patched with current MAC/BSSID.
- Dependencies: rtlwifi firmware helpers (`rtl_fw_page_write`, `rtl_fill_dummy`, `rtl_cmd_send_packet`), power-save and BT-coexistence state, H2C command encodings from `fw.h`, and numerous register definitions.
- Integration role: glue between host driver state and MCU firmware behavior; the rest of the driver uses this file to offload power save, reserved management frames, and rate-report handling.
- Risks: intense reliance on polling, magic register values, and firmware mailbox state. `_rtl92ee_fill_h2c_command()` busy-waits on a global `h2c_setinprogress` flag and hardware mailbox readiness. `reserved_page_packet` is mutable global data, so concurrent use would need careful serialization.
- Study notes: separate it into three concerns while reading: download path, H2C transport path, and feature-specific command builders.
