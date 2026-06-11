## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/reg.h`
Purpose: central RTL8192SE hardware definition header. It names MMIO register offsets, RF/BB register addresses, EEPROM/EFUSE offsets, interrupt bits, CAM/security fields, firmware command constants, and rate/power-control bitfields.

Important symbols/configuration:
- Register blocks are grouped by function: system (`REG_SYS_ISO_CTRL`, `REG_SYS_FUNC_EN`), MAC command/control (`CMDR`, `RCR`, `TCR`), FIFO/queue control, security (`REG_RWCAM`, `REG_SECR`), PCIe DMA rings (`THPDA`..`RDQDA`), BB/RF pages (`RFPGA0_*`, `ROFDM*`, `RCCK0_*`, `RF_*`).
- RX/TX control masks drive runtime behavior: `RCR_*`, `TCR_*`, `IMR_*`, `TPPOLL_*`.
- Power/EEPROM constants feed calibration paths: `EEPROM_*`, `EFUSE_*`, `FW_*`, `RF6052_MAX`-adjacent power limits via other headers.
- Many symbolic aliases preserve old naming (`MACIDR0`, `IDR0`, `RPWM`, `PCI_RPWM`).

Dependencies: relies on kernel `BIT()` and shared driver enums/macros from surrounding rtlwifi code.

Integration role: this is the hardware ABI for the rest of `rtl8192se`; `rf.c`, `sw.c`, `trx.c`, and PHY/HW code use these constants to program registers and interpret EEPROM/firmware state.

Risks:
- Duplicated or overlapping definitions can confuse audits (`DBG_PORT`/`DBG_PORT_SWITCH`, repeated `RCR_MXDMA_OFFSET`, `RCR_FIFO_OFFSET`).
- Heavy use of magic numeric register addresses means any chip-revision mismatch is dangerous.
- Firmware command values (`FW_*`) are opaque binary protocol constants; correctness depends on undocumented FW expectations.

Study notes: trace users of `RCR_*`, `IMR_*`, `RFPGA0_*`, `ROFDM*`, and `EEPROM_*` first; they connect most directly to RX/TX behavior and calibration logic.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.c`
Purpose: RTL8192SE RF6052 radio control and TX power programming.

Important symbols/configuration:
- `_rtl92s_get_powerbase()` derives OFDM/MCS power bases from EEPROM/efuse data, channel bandwidth, legacy-vs-HT diffs, and regulatory mode.
- `_rtl92s_set_antennadiff()` computes path-B minus path-A power delta and writes it into `RFPGA0_TXGAINSTAGE`.
- `_rtl92s_get_txpower_writeval_byregulatory()` applies regulatory policy `eeprom_regulatory` 0..3 and dynamic high-power overrides.
- `_rtl92s_write_ofdm_powerreg()` clamps per-byte TX power to `RF6052_MAX_TX_PWR` and protects 2T2R path-B from overflow/underflow.
- Public entry points are `rtl92s_phy_rf6052_set_ofdmtxpower()`, `rtl92s_phy_rf6052_set_ccktxpower()`, `rtl92s_phy_rf6052_config()`, `rtl92s_phy_rf6052_set_bandwidth()`.

Dependencies:
- Uses rtlwifi core state via `rtl_priv`, `rtl_phy`, `rtl_efuse`, `rtl_mac`.
- Programs BB/RF through `rtl_set_bbreg`, `rtl_set_rfreg`, `rtl92s_phy_query_bb_reg`, `rtl92s_phy_config_rf`.
- Consumes register constants from `reg.h` and RF limits from `rf.h`.

Integration role: this is the chip-specific calibration/programming layer beneath higher-level channel/bandwidth/power decisions in PHY/HW code.

Risks:
- Channel arrays are indexed with `chnl - 1`; invalid channel input would underflow.
- Regulatory behavior is encoded as raw integer cases with no enum typing.
- Dynamic TX power overrides replace calculated values with fixed patterns (`0x10101010` or `0x0`), so debugging throughput/power anomalies needs both DM and RF paths.

Study notes: read alongside EEPROM fields in `reg.h` and PHY helpers in `phy.c`; the main logic is “EEPROM power tables -> regulatory transform -> register writes”.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/rf.h`
Purpose: small public header for RTL8192SE RF functions.

Important symbols/configuration:
- `RF6052_MAX_TX_PWR` defines the per-byte TX power clamp used in `rf.c`.
- Declares bandwidth, RF config, CCK power, and OFDM power entry points.

Dependencies: needs `struct ieee80211_hw` and `u8` from included kernel/rtlwifi headers via includers.

Integration role: interface boundary between PHY/HW orchestration code and this chip’s RF6052 implementation.

Risks:
- Minimal validation surface; all semantic constraints are implicit in callers.
- Header exposes only max TX power constant, so most RF programming behavior remains non-self-describing.

Study notes: use as the index to find radio bring-up and TX power paths; all implementations are in `rf.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/sw.c`
Purpose: software-side initialization and module registration for the RTL8192SE PCI driver.

Important symbols/configuration:
- `rtl92s_init_aspm_vars()` seeds PCIe ASPM policy knobs in `struct rtl_pci`.
- `rtl92se_fw_cb()` is the async firmware-load completion path for `rtlwifi/rtl8192sefw.bin`.
- `rtl92s_init_sw_vars()` initializes DM defaults, RX config (`RCR_*`), IRQ masks (`IMR_*`), power-save policy, firmware buffer allocation, and async firmware request.
- `rtl8192se_hal_ops` wires this chipset into generic rtlwifi callbacks.
- `rtl92se_hal_cfg` maps rtlwifi abstract register IDs to 8192SE register constants and security/interrupt/rate capabilities.
- Module metadata exposes PCI IDs and module params (`swenc`, `ips`, `swlps`, `fwlps`, `aspm`, debug knobs).

Dependencies:
- Tied to rtlwifi core types and callbacks from `wifi.h`, `core.h`, `pci.h`, plus chip-local `phy`, `dm`, `fw`, `hw`, `trx`, `led`.
- Uses kernel firmware API and module macros.

Integration role: this is the chip binding layer that plugs RTL8192SE into the common rtlwifi PCI framework.

Risks:
- Firmware loading is async; consumers must respect `firmware_loading_complete`.
- `rtl92se_is_tx_desc_closed()` ignores its `index` parameter and checks `ring->idx`, so callers must match that behavior.
- RX acceptance mask is permissive (`RCR_ACRC32`, `RCR_AICV`, PHY status capture), which is intentional for driver processing but increases descriptor churn.

Study notes: `rtl92se_hal_cfg.maps[]` is the quickest way to understand how generic rtlwifi operations land on 8192SE hardware.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.c`
Purpose: compiled-in initialization tables for RTL8192SE MAC/BB/RF/AGC programming.

Important symbols/configuration:
- `rtl8192sephy_reg_2t2rarray` is the main PHY/BB register bootstrap script.
- `rtl8192sephy_changeto_1t1rarray` and `rtl8192sephy_changeto_1t2rarray` apply antenna-path topology changes.
- `rtl8192sephy_reg_array_pg` looks like per-group TX power programming data.
- `rtl8192seradioa_1t_array`, `rtl8192seradiob_array`, `rtl8192seradiob_gm_array` are RF register write sequences.
- `rtl8192semac_2t_array` and `rtl8192seagctab_array` provide MAC defaults and AGC curve data.

Dependencies: only includes `table.h`; consumers elsewhere interpret these arrays.

Integration role: data-driven hardware bring-up. PHY/RF init code can replay these tables instead of hardcoding many individual writes.

Risks:
- Pure magic-number blobs with no inline schema; correctness depends on matching parser logic and exact chip revision.
- A single wrong word changes hardware state silently.
- Table names imply topology/chip assumptions not enforced by types.

Study notes: pair each array with the function that replays it; register addresses align with `reg.h` constants, which helps decode notable entries.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/table.h`
Purpose: declarations and length constants for the compiled-in RTL8192SE tables.

Important symbols/configuration:
- Length macros such as `PHY_REG_2T2RARRAYLENGTH`, `RADIOA_1T_ARRAYLENGTH`, `AGCTAB_ARRAYLENGTH`.
- `extern` declarations expose the arrays from `table.c`.

Dependencies: only Linux integer types.

Integration role: enforces array size expectations between table producers and initialization consumers.

Risks:
- Lengths are manual constants; mismatch with actual initializers would be a build-time or runtime parser hazard depending on usage.
- No structural typing beyond raw `u32` arrays.

Study notes: lengths reveal the tuple encoding style: some arrays are address/value pairs, others are address/mask/value triplets.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.c`
Purpose: descriptor construction/parsing and RX PHY-stat translation for RTL8192SE PCI TX/RX.

Important symbols/configuration:
- `_rtl92se_map_hwqueue_to_fwqueue()` maps mac80211 traffic to firmware queue selectors, including the EAPOL priority-7 quirk.
- `_rtl92se_query_rxphystatus()` decodes CCK vs OFDM/HT PHY reports into RSSI, EVM, signal quality, and per-path metrics.
- `rtl92se_rx_query_desc()` parses RX descriptors into `rtl_stats` and `ieee80211_rx_status`, including robust-management decryption handling.
- `rtl92se_tx_fill_desc()` builds normal TX descriptors: rate, bandwidth, RTS/CTS, security type, aggregation, DMA buffer address.
- `rtl92se_tx_fill_cmddesc()` builds firmware-download and H2C command descriptors.
- `rtl92se_set_desc()`, `rtl92se_get_desc()`, `rtl92se_tx_polling()` are generic descriptor access helpers used by the PCI layer.

Dependencies:
- Consumes rtlwifi descriptor accessor macros/functions from `trx.h`/other local headers.
- Depends heavily on mac80211 frame helpers and rtlwifi signal-processing helpers.

Integration role: this file is the hardware-facing packet ABI layer between mac80211 packets and RTL8192SE DMA rings.

Risks:
- DMA mappings are created here; unmap lifecycle is elsewhere and must stay matched.
- TX short-gi/short-preamble code sets `tx_short` to `0` when enabled, which is surprising and worth verifying against descriptor semantics.
- RX signal math is chipset-specific and empirical; changes here can affect roaming/rate control without obvious functional failures.
- `set_desc`/`get_desc` only handle a small subset of descriptor fields and warn on others.

Study notes: study descriptor field helpers together with `reg.h` queue bits and any descriptor layout macros in unseen headers; this is protocol/ABI-critical code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192se/trx.h`
Purpose: public prototypes for RTL8192SE TX/RX descriptor handling.

Important symbols/configuration:
- Declares normal TX, command TX, RX parse, generic set/get descriptor helpers, and TX polling.

Dependencies: relies on rtlwifi/mac80211 types through includers.

Integration role: interface used by `sw.c` to populate `rtl_hal_ops` and by other chip-local code.

Risks:
- Header documents no descriptor ownership/lifetime rules; callers must already know the PCI ring protocol.
- `pbd_desc_tx` is exposed in the TX prototype even though the implementation does not use it.

Study notes: the header is thin; the real contract is encoded in `trx.c` and the common PCI code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/Makefile`
Purpose: Kbuild manifest for the RTL8723AE driver object.

Important symbols/configuration:
- `rtl8723ae-objs` lists the compilation units that make up `rtl8723ae.o`.
- `obj-$(CONFIG_RTL8723AE) += rtl8723ae.o` ties build inclusion to the kernel config option.

Dependencies: Linux Kbuild only.

Integration role: defines the link composition for this chipset-specific rtlwifi module.

Risks:
- Ordering matters only if there are unusual linker dependencies, but missing a file here would silently drop functionality.
- This file shows `btc` functionality is split across `hal_bt_coexist.o` and `hal_btc.o`, which is useful for navigating coexist logic.

Study notes: use it as the authoritative file inventory for RTL8723AE.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/btc.h`
Purpose: tiny header for Bluetooth coexistence C2H bookkeeping.

Important symbols/configuration:
- `struct bt_coexist_c2h_info` tracks whether a BT C2H message was seen and whether it should be parsed.

Dependencies: includes shared rtlwifi types and `hal_bt_coexist.h`.

Integration role: part of the BT coexistence state model, likely embedded in a larger rtlwifi BT/coexist structure from unseen headers.

Risks:
- Very little local context; semantics of `no_parse_c2h` and `has_c2h` depend on external code.
- Thin wrapper suggests the actual coexist ABI is spread across several headers.

Study notes: this header is mostly a breadcrumb to the wider BT coexistence subsystem.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/def.h`
Purpose: RTL8723AE chipset definitions for silicon versioning, RF topology, descriptor queue/rate enums, and a few wire-format structs.

Important symbols/configuration:
- Version/cut decoding macros: `GET_CVID_*`, `IS_8723_SERIES`, `IS_1T1R`, `IS_VENDOR_8723A_B_CUT`.
- Power/RF/interface enums: `rf_optype`, `rf_power_state`, `power_policy_config`, `interface_select_pci`.
- Descriptor queue selectors (`QSLT_*`) and rate enumeration (`DESC92C_*`) form a hardware/firmware ABI.
- `struct phy_sts_cck_8723e_t` and `struct h2c_cmd_8723e` define small packet/command layouts.

Dependencies: depends on `BIT()` and standard rtlwifi/kernel types.

Integration role: shared semantic vocabulary across PHY, DM, FW, and BT coexistence code.

Risks:
- Many bitfield/version macros assume exact encoding of `rtlhal->version`; misuse would mis-detect silicon capabilities.
- Rate enum naming uses `92C` prefixes in a 8723AE driver, reflecting code reuse and potential confusion.

Study notes: this header is the best map for version-based conditionals in the 8723AE code.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.c`
Purpose: dynamic-mechanism controller for RTL8723AE: DIG, false-alarm accounting, dynamic TX power, EDCA tuning, RF-saving, rate adaptation refresh, and BT coexist watchdog hooks.

Important symbols/configuration:
- DIG path: `rtl8723e_dm_false_alarm_counter_statistics()`, `rtl92c_dm_ctrl_initgain_by_fa()`, `rtl92c_dm_ctrl_initgain_by_rssi()`, `rtl8723e_dm_write_dig()`.
- CCK packet-detect threshold switching uses `RCCK0_CCA` and `RCCK0_SYSTEM`.
- Dynamic TX power uses `TX_POWER_NEAR_FIELD_THRESH_*` and calls `rtl8723e_phy_set_txpower_level()` when level changes.
- EDCA turbo rewrites `REG_EDCA_BE_PARAM` based on uni-cast TX/RX balance and BT-provided EDCA overrides.
- RF/baseband power saving manipulates `RFPGA0_XCD_*`, `ROFDM0_AGCPARAMETER1`, and raw BB addresses.
- `rtl8723e_dm_watchdog()` is the top-level periodic entry, gated by RF power state and firmware LPS state.

Dependencies:
- Uses rtlwifi common DM helpers from `../rtl8723com/dm_common.h`.
- Calls PHY, HW-reg, BT coexist, and MAC state helpers.
- Consumes thresholds/macros from `dm.h` and register names from `reg.h`.

Integration role: periodic runtime adaptation layer between observed link conditions and hardware tuning.

Risks:
- Many heuristics are static thresholds and magic values; behavior changes can be nonlinear.
- Several functions are stubs or no-ops (`rtl8723e_dm_pwdb_monitor`, `rtl8723e_dm_check_txpower_tracking`), indicating incomplete feature paths.
- Static locals (`binitialized`, cached register snapshots) make behavior stateful across calls and harder to reason about.
- Raw register writes to unnamed addresses (`0xa74`, `0x818`) reduce maintainability.

Study notes: start from `rtl8723e_dm_watchdog()` and follow the call tree; that reveals which mechanisms are truly active.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/dm.h`
Purpose: public constants and prototypes for RTL8723AE dynamic-mechanism code.

Important symbols/configuration:
- Thresholds for DIG, bandwidth switching, TX high-power levels, and BT-related RSSI state macros.
- Enumerations for DIG operations, 1R/2R CCA, RF-save state, antenna selection.
- `GET_UNDECORATED_AVERAGE_RSSI()` macro centralizes RSSI source selection by mode.

Dependencies: relies on generic bitfield helpers like `BIT_OFFSET_LEN_MASK_32` from included headers.

Integration role: shared control-plane constants used by `dm.c` and BT coexist code.

Risks:
- Threshold values are policy encoded as macros; tuning changes require rebuilds and can affect multiple subsystems.
- Similar-sounding BT RSSI-state macros in DM and coexist code invite confusion.

Study notes: useful as a glossary for interpreting watchdog decisions in `dm.c`.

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

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/fw.h`
Purpose: firmware-interface constants, H2C field setters, and public FW helper declarations.

Important symbols/configuration:
- Firmware image geometry: `FW_8192C_SIZE`, address range, page size.
- `IS_FW_HEADER_EXIST()` recognizes expected firmware signatures.
- `SET_H2CCMD_*` macros define the byte-level layout for several small H2C commands.
- Declares public FW helper APIs used by other subsystems.

Dependencies: none beyond base types pulled by includers.

Integration role: compact ABI definition for host-to-firmware command packing.

Risks:
- Setter macros write raw bytes with no bounds checking.
- Header still uses `8192C` naming for a 8723AE path, reflecting shared firmware conventions but adding naming noise.

Study notes: pair each macro with callers in `fw.c` to reconstruct the H2C protocol.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.c`
Purpose: low-level Bluetooth coexistence helpers for 8723AE, mostly state classification and simple hardware/FW knobs.

Important symbols/configuration:
- `_rtl8723_dm_bt_check_wifi_state()` derives coexistence state bits from Wi-Fi traffic mode and channel width.
- `rtl8723e_dm_bt_check_coex_rssi_state()` and `...state1()` implement hysteretic RSSI-state classification against configurable thresholds.
- `rtl8723e_dm_bt_get_rx_ss()` provides the coexistence RSSI input.
- `rtl8723e_dm_bt_balance()`, `rtl8723e_dm_bt_agc_table()`, `rtl8723e_dm_bt_bb_back_off_level()` push coexistence knobs into H2C or direct RF/BB writes.
- `rtl8723e_dm_bt_*_all_off()` wrappers gate full FW/SW/HW coexist disable flows.

Dependencies:
- Calls into PHY register helpers, FW H2C sender, and higher-level coexist entry points in `hal_btc.c`.
- Uses coexistence bit definitions from `hal_bt_coexist.h`.

Integration role: utility layer beneath the policy engine in `hal_btc.c` and the DM watchdog in `dm.c`.

Risks:
- `rtl8723e_dm_bt_reject_ap_aggregated_packet()` is a stub, so policy may request a behavior that is never enforced.
- `bt_operation_on` is a file-static global, so coexistence state depends on hidden shared mutable state.
- Hysteresis logic mutates bitfields and “previous” state variables; debugging requires watching both.

Study notes: this file mostly provides primitives; the actual policy selection happens in `hal_btc.c`.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_bt_coexist.h`
Purpose: BT coexistence constants, state-bit definitions, thresholds, and helper prototypes.

Important symbols/configuration:
- Defines coexistence state bitmaps (`BT_COEX_STATE_*`) used across DM/BTC logic.
- Provides BT RSSI state encodings, PTA/TDMA mode constants, profile/mechanism IDs, and `BTINFO_B_*` C2H flag bits.
- Exposes helper prototypes for coexistence control and status checks.

Dependencies: includes shared rtlwifi types.

Integration role: shared contract between coexistence policy (`hal_btc.c`), helper implementation (`hal_bt_coexist.c`), and the DM watchdog.

Risks:
- State space is large and encoded in bitmaps rather than typed structs/enums, making invalid combinations easy.
- Similar names for “profile”, “mechanism”, “state”, and “info” bits are easy to mix up.

Study notes: keep this open when reading `hal_btc.c`; most policy branches are toggling these bits.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.c`
Purpose: main Bluetooth coexistence policy engine for RTL8723AE, including H2C/C2H handling, hardware counter monitoring, and policy application.

Important symbols/configuration:
- `rtl8723e_dm_bt_turn_off_bt_coexist_before_enter_lps()` disables coexistence logic before IPS/LPS transitions.
- `rtl_8723e_bt_wifi_media_status_notify()` sends media/channel/bandwidth status to firmware via H2C `0x19`.
- `rtl8723e_dm_bt_set_bt_dm()` is the central actuator: compares new `struct btdm_8723` policy against cached state and programs FW/SW/HW coexist controls.
- `_rtl8723e_dm_bt_coexist_2_ant()` chooses policy based on BT info flags, Wi-Fi state, BT counters, and inquiry/page activity.
- `rtl8723e_dm_bt_coexist_8723()` is the top-level periodic executor: query BT info, read counters, check BT enabled, dispatch 1-ant vs 2-ant policy.
- `rtl_8723e_c2h_command_handle()` parses firmware C2H events, especially `C2H_V0_BT_INFO`, and feeds BT-info parsing/state updates.

Dependencies:
- Depends on `hal_bt_coexist.h`, `fw.h`, `phy.h`, `def.h`, and shared `rtl8723com/phy_common.h`.
- Uses many H2C command IDs as raw literals (`0x3a`, `0x21`, `0x14`, `0x33`, etc.).
- Shares global coexistence state through `rtlpriv->btcoexist` and file-static `hal_coex_8723`.

Integration role: this is the policy layer bridging Wi-Fi runtime state, firmware BT reports, and concrete coexistence programming.

Risks:
- Large amount of policy is encoded as magic register values and H2C byte sequences; behavior is difficult to verify without hardware knowledge.
- Coexistence decisions rely on cached global state and hysteresis; stale C2H or missed counter updates can skew policy.
- Many firmware command IDs are unnamed numerically in code, which obscures protocol intent.
- The 1-antenna coexist path is effectively unimplemented (`_rtl8723e_dm_bt_coexist_1_ant()` returns immediately).

Study notes: read in this order: C2H parser, BT counter monitor, `_rtl8723e_dm_bt_coexist_2_ant()`, then `rtl8723e_dm_bt_set_bt_dm()`. That reconstructs the full control loop.

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.h`
Purpose: public definitions for the 8723AE Bluetooth coexistence policy layer.

Important symbols/configuration:
- Counter thresholds and levels (`BT_TXRX_CNT_THRES_*`, `BT_TXRX_CNT_LEVEL_*`).
- TDMA/PTA/RF-corner/rate-adaptation control constants.
- C2H event IDs (`enum rtl8723e_c2h_evt_v0`), BT states/spec enums, and `struct c2h_evt_hdr`.
- Declares public entry points for coexistence execution, C2H handling, media-status notification, and pre-LPS shutdown.

Dependencies: includes `btc.h` and `hal_bt_coexist.h`.

Integration role: header contract for the BT coexistence engine and its firmware event interface.

Risks:
- Reuses many numeric literals and cross-header definitions; understanding command/event flow requires reading multiple headers together.
- `BT_INFO_STATE_MAX = 7` appears lower than some preceding enum values, which is easy to misuse if treated as count/end marker.

Study notes: this header is the protocol/policy glossary for `hal_btc.c`; the C2H event enum is especially useful when tracing firmware callbacks.
