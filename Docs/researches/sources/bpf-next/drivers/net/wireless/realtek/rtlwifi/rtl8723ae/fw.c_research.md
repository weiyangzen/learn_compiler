# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.c

Source group: `group-002872-7f9dad40de04`
Grouped report: `Docs/researches/groups/group-002872-7f9dad40de04_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.c`
Purpose: firmware command transport and reserved-page management for RTL8723AE.

Important symbols/configuration:
- `_rtl8723e_check_fw_read_last_h2c()` checks whether firmware consumed the previous H2C mailbox slot.
- `_rtl8723e_fill_h2c_command()` serializes 1..5-byte H2C commands into one of four HMEBOX/HMEBOX_EXT mailboxes with spinlock-based exclusion and polling.
- `rtl8723e_fill_h2c_cmd()` validates `fw_ready` and wraps the raw sender.
- `rtl8723e_set_fw_pwrmode_cmd()`, `rtl8723e_set_fw_joinbss_report_cmd()`, `rtl8723e_set_p2p_ps_offload_cmd()` are higher-level firmware control messages.
- `reserved_page_packet[]` is a baked 768-byte buffer containing beacon, PS-Poll, null-data, and probe-response templates for firmware offload.
- `rtl8723e_set_fw_rsvdpagepkt()` patches MAC/BSSID/AID into those templates, sends them via `rtl_cmd_send_packet()`, then informs firmware of page locations.

Dependencies:
- Uses FW command macros from `fw.h`, register names from `reg.h`, and shared FW helpers from `../rtl8723com/fw_common.h`.
- Needs mac80211 address state and rtlwifi power/P2P state.

Integration role: this is the host side of the firmware mailbox protocol and reserved-frame offload path.

Risks:
- Busy-wait loops with `udelay()` and hardcoded retry limits can stall under firmware issues.
- H2C payload handling only supports command lengths up to 5 bytes in this implementation.
- Reserved-page contents are hardcoded binary 802.11 frames; template drift from current capabilities would be subtle.
- `b_dl_finished` parameter is unused in `rtl8723e_set_fw_rsvdpagepkt()`.

Study notes: treat H2C mailboxes and reserved pages as firmware ABI. The exact byte layout matters more than the C control flow.
