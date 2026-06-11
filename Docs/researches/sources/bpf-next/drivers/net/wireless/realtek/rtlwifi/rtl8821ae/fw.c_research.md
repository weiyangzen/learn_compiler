# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.c

Source group: `group-002876-084c6f60f2c7`
Grouped report: `Docs/researches/groups/group-002876-084c6f60f2c7_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/fw.c`
This file implements firmware lifecycle and firmware command transport: download/reset, H2C mailbox writes, reserved-page packet setup, WoWLAN/AOAC commands, P2P offload commands, and one C2H handler feeding rate info back into DM.

Important symbols/configuration:
- `_rtl8821ae_enable_fw_download()`, `_rtl8821ae_write_fw()`, `_rtl8821ae_fw_free_to_go()`: the download sequence, page writes, checksum polling, and ready handshake.
- `_rtl8821ae_fill_h2c_command()`: serialized mailbox writer using `rtlhal->last_hmeboxnum` and `rtlhal->h2c_setinprogress`.
- `rtl8821ae_fill_h2c_cmd()`: public wrapper that refuses commands until `fw_ready`.
- `rtl8821ae_firmware_selfreset()`: chip-specific MCU reset toggling `REG_RSV_CTRL+1` and `REG_SYS_FUNC_EN+1`.
- Power/WoWLAN commands: `rtl8821ae_set_fw_pwrmode_cmd()`, `rtl8821ae_set_fw_wowlan_mode()`, `rtl8821ae_set_fw_remote_wake_ctrl_cmd()`, `rtl8821ae_set_fw_keep_alive_cmd()`, `rtl8821ae_set_fw_disconnect_decision_ctrl_cmd()`, `rtl8821ae_set_fw_global_info_cmd()`.
- Reserved-page buffers: `reserved_page_packet_8821[]` and `reserved_page_packet_8812[]`, plus corresponding `rtl8821ae_set_fw_rsvdpagepkt()` / `rtl8812ae_set_fw_rsvdpagepkt()`.
- `rtl8821ae_c2h_ra_report_handler()`: converts firmware-reported rate and feeds `rtl8821ae_dm_update_init_rate()`.

Dependencies:
- Uses common register IO, skb allocation, packet injection (`rtl_cmd_send_packet`), firmware image pointers from `rtl_hal`, and shared MAC/PS/security state.
- Depends on H2C field macros from `fw.h`.
- Cross-calls into DM (`rtl8821ae_hw_rate_to_mrate`, `rtl8821ae_dm_update_init_rate`) and into coexistence logic for LPS decisions.

Integration role:
- This is the firmware boundary layer for the driver.
- It translates driver state into compact H2C command payloads and prepares firmware-owned reserved packets for PS/WoWLAN features.

Risks:
- Mailbox writes are timing-sensitive and rely on polling plus a shared in-progress flag; races or firmware stalls can strand commands.
- Firmware download error propagation is weak: `rtl8821ae_download_fw()` logs failures but still returns `0` at the end.
- Large static reserved-page templates are hard to audit and easy to corrupt with small edits.
- Several paths are chip-specific but share helpers and naming, so confusing 8812 vs 8821 packet geometry (512-byte vs 256-byte pages) is an obvious hazard.

Study notes:
- Start with `rtl8821ae_download_fw()` and `_rtl8821ae_fill_h2c_command()`; most other helpers are payload builders on top.
- The reserved-page setup is effectively binary tooling embedded as C arrays; page size and page index constants matter more than control flow.
