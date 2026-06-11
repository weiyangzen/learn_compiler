# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.c

Source group: `group-002874-dc1577dd4b67`
Grouped report: `Docs/researches/groups/group-002874-dc1577dd4b67_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723be/fw.c`
- Purpose: firmware command transport and firmware-facing control helpers: H2C submission, power-mode commands, media-status reporting, reserved-page download, and P2P power-save offload.
- Important symbols:
  - `_rtl8723be_fill_h2c_command()` is the core mailbox writer with `last_hmeboxnum`, `h2c_lock`, polling on `REG_HMETFR`, and support for 1-7 byte commands.
  - Public wrappers: `rtl8723be_fill_h2c_cmd()`, `rtl8723be_set_fw_pwrmode_cmd()`, `rtl8723be_set_fw_media_status_rpt_cmd()`, `rtl8723be_set_fw_rsvdpagepkt()`, `rtl8723be_set_p2p_ps_offload_cmd()`.
  - Static `reserved_page_packet[]` embeds canned beacon/PS-Poll/null/probe-response/QoS-null frames.
- Dependencies: `fw.h` H2C IDs/macros, MAC/association state from `rtl_mac`, power-save state from `rtl_ps_ctl`, BT-coexist callbacks, skb allocation and the lower-layer `rtl_cmd_send_packet()`.
- Integration role: bridges driver policy to firmware behavior. `dm.c` uses it for RSSI reports; `hw.c` uses it for FW power mode, join-BSS report, keep-alive, reserved pages, and P2P PS offload.
- Risks:
  - Busy-wait polling with `udelay()` around firmware mailboxes and status bits can stall if firmware wedges.
  - `reserved_page_packet[]` is static template data patched in place before transmission; correctness depends on field offsets/macros being exact.
  - Error handling mostly logs and returns; mailbox starvation or FW non-response can silently degrade features.
- Study notes: the most important path is H2C box selection plus the 4-byte/extended-box split; that explains how the rest of the driver communicates with firmware.
