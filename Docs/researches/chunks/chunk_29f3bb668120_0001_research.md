# Chunk Research: chunk_29f3bb668120_0001

Source path: `sources/linux/drivers/net/wireless/realtek/rtw89/fw.c`
Line range: 1-9120

## Scope

This chunk is the large opening slice of the Realtek `rtw89` firmware implementation. It covers firmware request/recognition/download, multi-firmware and firmware-element parsing, firmware feature gating, H2C packet construction, many MAC/PHY/BTC/RF firmware commands, C2H dispatch, register-based firmware mailbox access, firmware log decoding, packet offload support, scan-channel offload preparation, and the start of hardware-scan P2P NoA beacon handling.

The range starts at the file header/includes and ends inside `rtw89_hw_scan_update_beacon_noa()`, after the loop has filtered active P2P AP interfaces and before the per-link NoA update body is visible.

## APIs And Data Defined

- Firmware allocation and readiness APIs: `rtw89_fw_h2c_alloc_skb_with_hdr()`, `rtw89_fw_h2c_alloc_skb_no_hdr()`, `rtw89_fw_check_rdy()`, `rtw89_fw_download()`, `__rtw89_fw_download()`, `rtw89_wait_firmware_completion()`, `rtw89_load_firmware_work()`, and `rtw89_unload_firmware()`.
- Firmware recognition APIs: `rtw89_fw_recognize()`, `__rtw89_fw_recognize()`, `rtw89_fw_recognize_elements()`, `rtw89_early_fw_feature_recognize()`, and many element handlers for BB/RF tables, BBMCU firmware, regulatory data, TX power tables, TX power tracking, RFK log formats, AFE power sequence, diagnostic MAC data, and TX compensation.
- Firmware download helpers parse v0/v1 firmware headers, secure sections, formatted MSS key pools, blacklist metadata, dynamic headers, section lengths, and download addresses. Download then sends a firmware header H2C followed by section fragments, optionally replacing secure key/signature material before sending.
- Firmware feature state is populated from `fw_feat_tbl[]` using chip id and firmware version predicates. Features gate later behavior such as scan-offload formats, address CAM versions, RFK command variants, beacon tracking/loss handling, LPS options, crash-trigger types, and BE/AX command compatibility.
- H2C command APIs in this chunk cover address/BSSID CAM, DCTL/DMAC tables, BA CAM, firmware log config, general packet offload, LPS parameters/channel info, P2P action, CMAC/CCTL tables, beacon updates, TBTT/power level/role/join state, DBCC, MACID pause/sleep, EDCA, TSF toggle, offload config, TX duty, beacon filter, RSSI/TP offload, rate adaptation, BTC coexistence driver info, packet offload add/delete, scan list/offload, TRX protection, RF register access, MCC/RF notifications, and RFK offloads.
- C2H and mailbox APIs include `rtw89_fw_c2h_irqsafe()`, `rtw89_fw_c2h_work()`, `rtw89_fw_c2h_dummy_handler()`, `rtw89_fw_c2h_purge_obsoleted_scan_events()`, `rtw89_fw_msg_reg()`, and `rtw89_fw_st_dbg_dump()`.
- Scan APIs in this chunk include AX/BE PNO channel list construction, AX/BE normal hardware scan channel preparation/add/free helpers, probe-request packet-offload construction, 6 GHz RNR probe handling for AX, and scan cleanup/release helpers.
- Exported symbols visible in this chunk include several firmware H2C entry points used by other driver modules, such as DCTL/DMAC table updates, BA CAM updates, CMAC table variants, beacon updates, and scan helpers.
- Local packet templates and packed structs define EAPOL 2/2, SA Query, and ARP response payloads used by general packet/offload flows.

## Control Flow

Firmware load flow:

1. `rtw89_load_firmware_work()` requests the chip-selected firmware file and completes `fw.req.completion`.
2. `rtw89_fw_recognize()` picks normal/CE/B/WOW/log firmware suits, validates minimum variant firmware version, records version fields, recognizes features, and informs coexistence code.
3. `rtw89_fw_recognize_elements()` starts after the multi-firmware payload, walks aligned firmware elements, dispatches by element id through `__fw_element_handlers[]`, and verifies `chip->needed_fw_elms` were recognized.
4. `rtw89_fw_download()` retries `__rtw89_fw_download()` up to five times. The inner path disables/enables WCPU, downloads the selected suit and optional BBMCU suits, resets H2C/C2H sequence counters, waits for FreeRTOS readiness, and dumps FW debug state on failure.

Firmware-header parsing flow:

1. `rtw89_fw_hdr_parser()` selects v0 or v1 parser from `fw_suit->hdr_ver`.
2. The parser derives section count, header length, dynamic-header length, idmem share mode, DSP checksum state, and fragment size.
3. Security sections are passed to `__parse_security_section()`, which handles legacy MSS signature blocks or formatted MSS pools and can mark sections ignored or attach selected key data.
4. Parsers advance through all sections and require the final computed pointer to match the firmware image end.

H2C flow:

1. Helpers allocate SKBs with reserved H2C descriptor/header room.
2. Callers fill command payload fields with `le32_encode_bits()` or `SET_*` macros.
3. `rtw89_h2c_pkt_set_hdr()` prepends the 8-byte command header and advances `rtwdev->fw.h2c_seq`; firmware-download headers use a variant that does not advance the sequence.
4. Commands are sent through `rtw89_h2c_tx()` or, for commands needing firmware acknowledgment, `rtw89_h2c_tx_and_wait()`.

C2H flow:

1. `rtw89_fw_c2h_irqsafe()` parses category/class/function/length into the SKB control block.
2. Atomic-safe C2H messages are handled immediately; others are queued to `rtwdev->c2h_queue` and processed by `rtw89_fw_c2h_work()` under wiphy work context.
3. Dispatch goes to MAC, PHY, or BTC handlers based on category/class ranges; firmware log C2Hs avoid the generic hex dump.

Scan offload flow:

1. Probe-request templates are created per SSID and band, then uploaded with packet-offload H2Cs.
2. AX and BE channel-info lists are built from cfg80211 scan/sched-scan requests, with chip-specific fields for dwell/period, DFS/no-IR behavior, 6 GHz PSC/wildcard behavior, P2P/connected operating-channel inserts, and random sequence support.
3. Channel lists are uploaded in bounded batches using chip-generation-specific H2C formats.
4. Scan start/stop H2Cs use wait conditions for firmware scan-offload completion acknowledgments.

## State And Data Effects

- `rtwdev->fw` is mutated throughout: requested firmware pointer, suit pointers/sizes/versions, feature bits, H2C/C2H counters, log format dictionary, firmware-element data, secure-boot parsing state, and readiness flags.
- `rtwdev->flags` gains `RTW89_FLAG_FW_RDY` when firmware readiness polling succeeds, and C2H handling checks `RTW89_FLAG_RUNNING`.
- `rtwdev->rfe_data` may be allocated and populated from firmware TX power elements; `rtwdev->fw.elm_info` stores BB/RF/regulatory/RFK/AFE/diagnostic/TX-comp element references or allocated tables.
- Packet offload state uses `rtwdev->pkt_offload` bitmaps plus `scan_info.pkt_list[]` and WoW PNO packet lists. Add/delete commands acquire/release IDs only after firmware acknowledgment.
- Scan state uses `rtwdev->scan_info` fields including `scanning_vif`, `chan_list`, `op_chan`, `extra_op`, `seq`, `abort`, `connected`, and `delay`; cleanup resets the active request pointers and frees packet/channel lists.
- BTC coexistence commands copy state from `rtwdev->btc` substructures into firmware command payloads for init, role, control, TRX, OSI, and RFK information.
- RFK and RF notification H2Cs read channel, HAL, efuse, MLO/DBCC, RFK MCC, debug, and chip feature state, then send firmware-facing calibration requests.
- Firmware mailbox register access writes H2C register windows, bumps `h2c_counter`, waits for C2H register readiness, reads C2H windows, clears firmware control registers, and bumps `c2h_counter`.
- Hardware registers are accessed for firmware download status, FW debug dumps, TSF reads, secure boot/idmem setup, halt-H2C/C2H clearing, and mailbox control/counter operations.

## Dependencies

- Internal headers: `cam.h`, `chan.h`, `coex.h`, `debug.h`, `fw.h`, `mac.h`, `phy.h`, `ps.h`, `reg.h`, `util.h`, and `wow.h` define the command formats, feature bits, chip ops, register masks, state structs, and helpers used here.
- Linux/mac80211/cfg80211 APIs: firmware request/release, SKB allocation/manipulation, RCU link dereference, `ieee80211_beacon_get_tim()`, `ieee80211_probereq_get()`, cfg80211 scan requests, channel flags, P2P NoA descriptors, wait/completion primitives, bitmaps, and endian/bitfield helpers.
- Chip abstraction through `rtwdev->chip` and `chip->mac_def` supplies H2C descriptor size, chip generation/id, firmware names/formats, firmware blacklist, firmware download status/check-path operations, scan list operations, register windows, command IDs, BA CAM shape, supported bands, and feature requirements.
- MAC/PHY/BTC submodules provide the actual C2H handlers, RFK fill helpers, RF path/config functions, coexistence version recognition, P2P NoA helpers, CAM fill helpers, channel helpers, and H2C transmit primitive.
- Firmware binary layout types and H2C/C2H wire-format macros are mostly declared in `fw.h`; this C file is the implementation that validates those contracts and serializes command payloads.

## Risks And Invariants

- Firmware image parsing assumes section counts fit `FWDL_SECTION_MAX_NUM`; this chunk does not show an explicit parser-side bound before indexing `info->section_info[]`, so correctness depends on firmware format trust or earlier validation outside this visible code.
- Multi-firmware and element walking rely on little-endian sizes and aligned offsets. Off-by-one checks use `offset + elm_size >= firmware->size`, so boundary behavior must match the element format's required trailing alignment/header expectations.
- Secure firmware handling is sensitive: MSS signature, remap table size, selected key index, blacklist version/list bit, `ignore`, `len_override`, and key-copy decisions all influence what is actually downloaded.
- Many H2C payloads are firmware ABI contracts. Wrong feature gating, command length, field mask, endian conversion, or chip-generation branch can create firmware misconfiguration while compiling cleanly.
- H2C SKBs are manually owned. Most send failures free the SKB in a local `fail:` path; callers adding new paths must preserve this ownership pattern.
- RCU dereferenced mac80211 link/BSS/STA data is only valid within the visible `rcu_read_lock()` regions. New code must not retain those pointers beyond the lock.
- Scan offload state spans firmware packet IDs, local lists, cfg80211 request lifetime, and C2H scan events. Cleanup must free both firmware packet entries and local list nodes, and stale C2H scan events are filtered by `scan_info->seq`.
- AX and BE scan formats are different. Reusing one channel-info struct or H2C length limit for the other would corrupt firmware input.
- Connected scans insert operating-channel entries when accumulated off-channel time exceeds `RTW89_OFF_CHAN_TIME`; AX also avoids ending a batch with a `tx_null` operating-channel entry for specific USB chips.
- Register mailbox functions have different timeout paths for USB and non-USB HCI. These are polling interfaces and are sensitive to power/running state.
- Several functions use current chip feature bits to select old/new firmware command layouts. Feature-recognition errors can cascade into later H2C ABI mismatch.

## Unresolved Cross-Chunk References

- `rtw89_hw_scan_update_beacon_noa()` is incomplete in this chunk. The range ends just after `rtw89_vif_for_each_link(rtwvif, rtwvif_link, link_id)`, so the actual per-link NoA update call/body and the rest of hardware scan start/complete/abort/offload flow must be read from the next chunk.
- The forward declaration `rtw89_is_any_vif_connected_or_connecting()` is not defined in this range; it appears after line 9120 and likely participates in scan-offload start decisions.
- `rtw89_h2c_tx_and_wait()` is declared and used by packet/scan offload in this chunk but its implementation starts after line 9120.
- WoW H2C commands, MCC/MRC scheduling commands, AP info, MLO link config, and TX power table loading are listed later in `fw.c` after this chunk and are not covered here.
- Many concrete wire-format structs/macros are declared in `fw.h`, `cam.h`, `mac.h`, `phy.h`, `coex.h`, and related headers; this chunk shows their use but not all field definitions.
- C2H behavior depends on external handlers in MAC/PHY/BTC code, so this chunk only documents dispatch decisions, not the final event semantics.
