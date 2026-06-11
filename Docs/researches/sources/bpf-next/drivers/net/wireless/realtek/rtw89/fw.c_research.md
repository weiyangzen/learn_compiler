# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c/chunk-826db0875006-00001-of-00002_research.md` |
| 2 | 262144-324005 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c/chunk-826db0875006-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-826db0875006-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c`

This chunk is the main firmware-control implementation for Realtek `rtw89`: firmware recognition, secure header parsing, multi-firmware element parsing, firmware download, H2C command construction, C2H dispatch, packet offload, RF calibration offload, coexistence H2Cs, and hardware scan offload setup. The file is partial and ends inside `rtw89_hw_scan_update_beacon_noa()`.

Important symbols and configuration include `rtw89_fw_blacklist_default`, `rtw89_fw_hdr_parser_v0/v1()`, `rtw89_mfw_recognize()`, `rtw89_fw_recognize()`, `fw_feat_tbl[]`, `__fw_element_handlers[]`, `rtw89_fw_download()`, `rtw89_h2c_pkt_set_hdr()`, many `rtw89_fw_h2c_*()` command builders, and `rtw89_fw_c2h_*()` dispatch helpers. Firmware ABI data is encoded heavily through little-endian bitfield macros such as `le32_encode_bits()`, `le32_get_bits()`, and `FIELD_PREP()`.

Dependencies are broad: Linux firmware loading APIs, `sk_buff`, mac80211/cfg80211 helpers, RCU-protected vif/sta link access, Realtek chip descriptors, MAC/PHY/BT coexistence modules, register I/O helpers, wake-on-wireless, and packet offload state. Most external behavior is delegated through chip-specific callbacks like `mac_def->fwdl_get_status`, `fwdl_check_path_ready`, `disable_cpu`, `free_chan_list`, and `prep_chan_list`.

The firmware recognition path supports legacy single firmware and MFW containers. It validates MFW headers, selects firmware by type/CV, updates version metadata, enforces variant minimum versions, recognizes optional WOWLAN/log-format suits, and derives feature bits from `fw_feat_tbl[]`. Feature gates control ABI variants such as scan offload formats, address CAM versions, RFK notify formats, beacon tracking, MACID pause/sleep, and BE/AX differences.

Firmware parsing is ABI-sensitive. Header v0/v1 parsers compute section counts, dynamic header sizes, section download addresses, checksums, security-section MSS/MSSC data, and optional secure key replacement. Secure section parsing supports formatted MSS pools and older signature arrays. `__check_secure_blacklist()` can detect blacklisted secure firmware, but `__parse_security_section()` only warns with `WARN_ONCE()` and returns success, which is a security-relevant behavior to study before changing.

Firmware element handling builds runtime tables from appended firmware elements: BB/RF register tables, tx power configs, tx power tracking, RFK log formats, regulatory data, AFE sequences, diagnostics, TX compensation, and BBMCU images. The handler table maps element IDs to parser functions and optional log names. Required elements are tracked through `chip->needed_fw_elms`.

The download path parses the selected suit, tweaks the firmware header, sends the header via H2C, streams sections in `part_size` chunks, optionally overlays secure keys into the final chunk, and polls firmware-ready states. AX and BE generations differ in readiness checks and register setup. Failure handling dumps firmware download state and program counters.

Most exported/public `rtw89_fw_h2c_*()` functions allocate an SKB, fill an ABI-specific command struct or raw byte layout, attach an H2C header, and send through `rtw89_h2c_tx()` or `rtw89_h2c_tx_and_wait()`. Covered command families include CAM/DCTL/BA CAM, CMAC/DMAC defaults and association updates, beacon updates, power-save/LPS, role/join info, MACID pause, EDCA, packet offload, beacon filter/RSSI/throughput offload, rate adaptation, RF register/RFK offloads, Bluetooth coexistence driver info, and raw H2C injection.

C2H handling parses category/class/function/length into SKB control data, routes atomic-safe events directly, queues others to `wiphy_work`, and dispatches to MAC, PHY, or BTC handlers. Scan events can be purged by sequence to avoid stale processing.

Hardware scan support builds probe request packet offloads, AX/BE channel-list H2Cs, PNO scan lists, 6 GHz wildcard/RNR handling, off-channel scheduling, operating-channel insertion, and scan cleanup. The code carefully separates AX and BE channel info formats and uses firmware feature bits to choose older BE layouts.

Key risks are pointer arithmetic over untrusted firmware blobs, packed firmware ABI drift, endian/bitfield mistakes, silent optional-element fallback, resource cleanup on mid-path failure, RCU lifetime assumptions, scan/offload list ownership, and feature-gated struct-size mismatches. Notable visible footguns include many places where firmware-provided `size`, `num_ents`, or flexible payloads drive allocation or iteration, and a likely suspicious assignment in `rtw89_fw_h2c_default_cmac_tbl_be()` where preload data is written to `w1` while the mask is `m2`.

Study this file by following three flows: firmware load/recognize/download, H2C command construction/send/wait, and scan packet/channel offload lifecycle. Most command builders are repetitive, but the correctness depends on exact ABI fields, chip generation checks, and feature flags rather than local algorithmic complexity.

### Chunk 2: `chunk-826db0875006-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/fw.c`

This chunk covers Realtek `rtw89` firmware command orchestration for hardware scan, WoWLAN/offload features, MCC/MRC multi-channel scheduling, MLO link configuration, AP power-interrupt info, and firmware-provided RFE transmit-power table loading.

Important symbols and flows:

- `rtw89_hw_scan_start()`, `rtw89_hw_scan_complete()`, `rtw89_hw_scan_abort()`, `rtw89_hw_scan_offload()` manage firmware-assisted scanning. They clone the operating channel, choose scan MAC address, pause channel contexts, suspend DIG, relax RX filters, and later restore queues/RX sync/beacon/DIG state.
- `rtw89_hw_scan_set_extra_op_info()` optionally records another active interface as an extra operating channel when firmware supports `SCAN_OFFLOAD_EXTRA_OP`.
- WoW/offload H2C builders include `rtw89_fw_h2c_keep_alive()`, `rtw89_fw_h2c_arp_offload()`, `rtw89_fw_h2c_disconnect_detect()`, `rtw89_fw_h2c_cfg_pno()`, `rtw89_fw_h2c_wow_global()`, `rtw89_fw_h2c_wow_wakeup_ctrl()`, `rtw89_fw_h2c_wow_cam_update*()`, and `rtw89_fw_h2c_wow_gtk_ofld()`.
- MCC commands include add/start/stop/delete/reset/request-TSF/MACID-bitmap/sync/set-duration helpers. MRC commands similarly add/start/delete/request-TSF/update-bitmap/sync/update-duration.
- `rtw89_h2c_tx_and_wait()` is the shared synchronous H2C helper. It prepares a wait condition, sends the command, treats active SER recovery as an unreachable wait condition, and evaluates the wait result.
- `rtw89_fw_h2c_trigger_cpu_exception()` sends a firmware crash trigger command only if supported by firmware feature bits.
- `rtw89_fw_h2c_ap_info_refcount()` refcounts AP info enablement and tolerates H2C failure during SER recovery.
- `rtw89_fw_h2c_mlo_link_cfg()` sends MLO link enable/disable configuration and waits on an MLO condition.
- The transmit-power table section validates firmware table entries and loads by-rate, limit, RU limit, and TX-shape limit data into driver-side RFE parameter tables.

Dependencies visible in this chunk:

- Linux wireless/mac80211 APIs: `ieee80211_scan_completed()`, `ieee80211_stop_queues()`, `ieee80211_wake_queues()`, `cfg80211_scan_request`, scheduled scan config, MLD checks.
- Kernel networking/memory utilities: `sk_buff`, `skb_put()`, `dev_kfree_skb_any()`, `ether_addr_copy()`, `get_random_mask_addr()`, `refcount_*()`, `test_bit()`, `memchr_inv()`.
- rtw89 internal subsystems: channel context management, MAC H2C transport, firmware feature flags, PHY DIG control, scan state, WoW state, MCC/MRC wait state, MLO wait state, and TX power/RFE data structures.
- ABI-like firmware command layout is encoded through fixed command lengths, `RTW89_SET_FWCMD_*` macros, `le32_encode_bits()`, `cpu_to_le32()`, H2C category/class/function IDs, and wait-condition macros.

Integration role:

- This code is a firmware-command boundary layer. Higher-level driver operations provide structured state, and these helpers serialize it into H2C packets expected by Realtek firmware.
- Scan handling coordinates firmware scan offload with mac80211-visible queueing and completion semantics.
- WoW helpers program firmware packet templates, wake conditions, GTK rekey behavior, ARP responses, keep-alive, disconnect detection, and wake CAM patterns.
- MCC/MRC helpers configure time-sliced multi-role/multi-channel operation and synchronize TSF/duration state with firmware.
- RFE loading allows firmware-provided regulatory/power configuration to override or supplement initialized chip/RFE parameters.

Risks and edge cases:

- Many H2C packet builders rely on externally valid struct fields and firmware ABI macros; incorrect lengths or field ranges would silently corrupt command payloads.
- Several functions free `skb` only on send failure; ownership transfers to `rtw89_h2c_tx()`/`rtw89_h2c_tx_and_wait()` on success.
- Scan state restoration is order-sensitive. Comments note completion work must happen after channel setting for coexistence and before entity-mode progression for MCC.
- `rtw89_h2c_tx_and_wait()` returns positive values for intentionally unreachable waits during SER, so callers must distinguish `<0`, `0`, and `>0`.
- PNO config copies match-set SSIDs into fixed firmware structures; visible code assumes `nd_config` and count/length constraints were validated elsewhere.
- TX power table parsing defensively rejects entries with non-zero unknown extension bytes and out-of-range dimensions, which is important for forward/backward table compatibility.

Study notes:

- Treat every `H2C_*_LEN` and `struct_size()` calculation as firmware ABI material.
- The repeated H2C pattern is: allocate skb with header space, append payload length, fill payload fields, set H2C header, transmit or transmit-and-wait, free skb on error.
- Hardware scan is not just a firmware command; it temporarily alters RX filtering, channel-context scheduling, queue state, beacon behavior, and PHY DIG.
- The TX power loaders are good examples of defensive binary table parsing: validate entry size compatibility, validate enum/range dimensions, then write into indexed calibration tables.
