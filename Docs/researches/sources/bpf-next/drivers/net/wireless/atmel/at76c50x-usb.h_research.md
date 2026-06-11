# Research: sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.h

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/atmel/at76c50x-usb.h`
- **Purpose:** ABI/layout header for the Atmel USB driver: board IDs, command/MIB IDs, firmware header format, on-wire request/response structs, and the driver-private state container.
- **Important symbols/config:** `enum board_type`, command codes (`CMD_*`), MIB IDs (`MIB_*`), opmodes (`OPMODE_*`), WEP constants, default tunables (`DEF_*`), scan timing constants, and `CMD_COMPLETION_TIMEOUT`.
- **Protocol/layouts:** Defines packed hardware/firmware-visible structs such as `at76_card_config`, `at76_command`, `at76_req_scan`, `at76_req_join`, `mib_*`, `at76_fw_header`, and RX/TX buffer headers (`AT76_RX_HDRLEN`, `AT76_TX_HDRLEN`).
- **Integration role:** `struct at76_priv` is the hub for USB objects, work items, radio/scanning/WEP state, cached MIB buffer, firmware version, and `ieee80211_hw` handle. The `.c` file mutates this object under `priv->mtx`.
- **Dependencies:** Pulls in kernel/mac80211 constants like `ETH_ALEN`, `IEEE80211_MAX_FRAG_THRESHOLD`, `IW_ESSID_MAX_SIZE`, and little-endian types, so field sizes and offsets are part of driver/firmware compatibility.
- **Risks:** Packed layouts and offset-based MIB writes make field drift dangerous; `set_mib_buffer.index` is only `u8`, so all targeted fields must stay within that addressing model; WEP-only security structures reflect obsolete hardware capability.
- **Study notes:** Read this first when tracking USB control messages: almost every vendor/class request in the `.c` file serializes one of these packed structs.
