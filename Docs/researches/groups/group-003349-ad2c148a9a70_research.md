## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_intf.h`
- Purpose/role: top-level HAL contract between common driver logic and chip/bus backends. Key selectors are `HW_VAR_*`, `enum hal_def_variable`, `enum hal_odm_variable`, power-source flags like `RF_CHANGE_BY_*`, and generic entry points such as `rtw_hal_init`, `rtw_hal_set_hwreg`, `rtw_hal_{xmit,mgnt_xmit}`, `rtw_hal_{read,write}_{bb,rf}reg`, plus 8723B-specific hooks like `SetHwReg8723BS` and `rtl8723b_SetBeaconRelatedRegisters`. Depends on shared driver types (`struct adapter`, `struct sta_info`, `struct xmit_frame`, `enum channel_width`).
- Risks/study: most control surfaces are `u8`/enum selector APIs with weak typing, so caller/callee numeric agreement is critical. Study how generic `rtw_hal_*` shims dispatch to 8723BS SDIO implementations before changing any selector values or buffer formats.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pg.h`
- Purpose/role: EEPROM/efuse layout and TX power calibration constants for 8723B-class parts. Important items are `struct TxPowerInfo24G`, offsets like `EEPROM_TX_PWR_INX_8723B`, `EEPROM_MAC_ADDR_8723BS`, default thermal/crystal values, and RF/channel-group sizing macros.
- Risks/study: comments explicitly state `MAX_TX_COUNT` must remain `4` or efuse parsing breaks, so these constants are effectively ABI with the parser. Study this together with efuse parse routines in chip HAL headers before touching offsets or array sizes.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy.h`
- Purpose/role: common PHY/RF taxonomy header. Defines antenna-detection feature bits, RF type IDs, `enum rf_path`, wireless mode flags, and `struct SwChnlCmd`/`enum SwChnlCmdID` used to model channel-switch sequences.
- Risks/study: this is mostly shared vocabulary, but many values are consumed indirectly by register programming code. End comment says `__HAL_COMMON_H__` instead of the actual guard name, suggesting low-maintenance legacy code; verify actual users before pruning enums.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_cfg.h`
- Purpose/role: public prototypes for 8723B PHY/BB/RF configuration and channel/power control. Key APIs are `PHY_{Query,Set}{BB,RF}Reg_8723B`, `PHY_BBConfig8723B`, `PHY_RFConfig8723B`, `PHY_MACConfig8723B`, `PHY_SetTxPowerLevel8723B`, and `PHY_SetSwChnlBWMode8723B`; constants like `MAX_STALL_TIME`, `MAX_AGGR_NUM` shape polling/limits.
- Risks/study: these functions sit on the hardware boundary, so register semantics and timing matter more than local types. Trace callers from HAL init/channel-switch paths and confirm `enum channel_width` compatibility when changing signatures.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_phy_reg.h`
- Purpose/role: tiny register-mask header defining `bRFRegOffsetMask` for RF register accesses.
- Risks/study: single constant, but it directly constrains addressable RF register bits; changing it would alter low-level register encoding behavior. Treat as hardware ABI, not a style cleanup target.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_pwr_seq.h`
- Purpose/role: declarative 8723B power-transition script definitions. It includes `HalPwrSeqCmd.h`, enumerates state-transition lengths, and defines macro-expanded step tables such as `RTL8723B_TRANS_CARDEMU_TO_ACT`, `..._ACT_TO_LPS`, `..._SWLPS_TO_ACT`, with matching `extern struct wlan_pwr_cfg ..._flow[]` arrays.
- Risks/study: these macros encode register writes/polls/delays with interface masks, so ordering and step counts are part of the runtime contract. Any edit must keep the `_STEPS` counts synchronized with the emitted arrays and preserve USB/SDIO/PCI conditional behavior.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/hal_sdio.h`
- Purpose/role: SDIO-specific HAL helpers for TX page/OQT accounting. Key APIs are `rtw_hal_sdio_{max_txoqt_free_space,query_tx_freepage,update_tx_freepage}`, `rtw_hal_set_sdio_tx_max_length`, `rtw_hal_get_sdio_tx_max_length`, and `ffaddr2deviceId`.
- Risks/study: these helpers feed queue-to-pipe/page scheduling, so off-by-one errors can wedge transmission. The closing comment references `__RTW_LED_H_`, which is only a comment mismatch but signals copied legacy code.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/ieee80211.h`
- Purpose/role: large driver-local 802.11 utility header layered on top of `<linux/ieee80211.h>`. It defines hostapd ioctl IDs, station flags, WPA/RSN constants, rate tables, `struct ieee_param`, `struct sta_data`, IE parsing structures (`struct rtw_ieee802_11_elems`), and helpers such as `rtw_ieee802_11_parse_elems`, `rtw_get_wpa_ie`, `rtw_set_ie`, `rtw_mcs_rate`, `rtw_action_frame_parse`.
- Risks/study: this is an integration nexus across cfg80211, WPA handling, MLME, and AP mode; many buffers use flexible-array layouts and caller-supplied lengths. Visible macro risk: `IS_HT_RATE` references `MGN_MCS31`, which is not defined in this header, so resolve where that symbol comes from before assuming the macro is self-contained.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/ioctl_cfg80211.h`
- Purpose/role: cfg80211-facing adapter wrapper. `struct rtw_wdev_priv` stores `wireless_dev`, current scan request, monitor interface state, and power-management flags; exported helpers initialize/unregister the wiphy and report connect/disconnect/scan/action events to cfg80211.
- Risks/study: integration correctness depends on kernel cfg80211 API expectations and object lifetime of `scan_request`/monitor netdevs. Macros like `rtw_cfg80211_rx_mgmt` wrap kernel APIs directly, so kernel-version drift is the main maintenance pressure.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/osdep_intf.h`
- Purpose/role: OS-facing driver lifecycle and netdev hooks. It exposes device-object init/deinit, driver software init/free, thread/timer start-stop, IPS suspend/resume helpers, netdev registration, queue selection, and `netdev_open`.
- Risks/study: this is the seam between platform glue and common driver state; ordering across `rtw_init_drv_sw`, thread startup, `rtw_dev_unload`, and power transitions is likely fragile. Review with `osdep_service*_h` and power-control code when changing lifecycle sequencing.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/osdep_service.h`
- Purpose/role: common OS-abstraction veneer over Linux-specific services. Important pieces are status constants, `BIT0..BIT36`, queue/netif helpers, buffer helpers (`rtw_buf_free`, `rtw_buf_update`), circular buffer API (`struct rtw_cbuf` and helpers), and `rtw_sprintf`.
- Risks/study: bit constants above `BIT31` lack explicit `ULL` suffixes, so width assumptions depend on compiler integer promotion. `rtw_bug_check` currently always returns true, which makes it a stub rather than real validation.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/osdep_service_linux.h`
- Purpose/role: Linux implementation details for the OS-abstraction layer. It imports kernel headers, defines `struct __queue`, timer/work wrappers, netif queue helpers, netdev-private access (`rtw_netdev_priv`), and allocation APIs like `rtw_alloc_etherdev`.
- Risks/study: these helpers codify locking and scheduling assumptions used everywhere else. `_init_workitem` takes generic `void *` parameters and feeds `INIT_WORK`, so function signature mismatches would only surface at compile time or worse on older code paths.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8192c_recv.h`
- Purpose/role: shared receive-path definitions inherited from older 8192C code. It defines `struct phy_stat`, `MAX_RECVBUF_SZ`, `Rx_Smooth_Factor`, and prototypes for RX descriptor translation and signal parsing.
- Risks/study: cross-chip reuse means semantics may not perfectly match 8723B hardware. Study alongside `rtl8723b_recv.h` and RX descriptor macros before changing field interpretation.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_cmd.h`
- Purpose/role: 8723B firmware H2C command namespace and bitfield-pack macros. Key items are the `H2C_8723B_*` command IDs, per-command setters like `SET_8723B_H2CCMD_PWRMODE_PARM_*`, and exported firmware-control helpers such as `rtl8723b_set_FwPwrMode_cmd`, `rtl8723b_set_FwMacIdConfig_cmd`, `rtl8723b_download_rsvd_page`, `FillH2CCmd8723B`.
- Risks/study: these macros define on-wire firmware command layout, so byte/bit positions are ABI with the embedded firmware. Keep LE packing helpers and command lengths aligned with actual firmware expectations.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_dm.h`
- Purpose/role: dynamic-mechanism/ODM entry points for 8723B. It exposes DM private init plus normal/LPS watchdog functions.
- Risks/study: small surface area, but it plugs into periodic link/radio adaptation paths. Changes should be correlated with power-save and MLME timers, since DM has explicit in-LPS variants.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_hal.h`
- Purpose/role: central 8723B chip header aggregating HAL submodules. It defines firmware header structures (`struct rt_firmware`, `struct rt_firmware_hdr`), DMA/page sizing, efuse sizes, C2H event IDs, package types, and prototypes for firmware download/reset, efuse parsing, beacon init, C2H handling, and chip register/default-value helpers.
- Risks/study: this is the main chip-integration contract; many constants are hardware limits rather than tunables. `struct rt_firmware_hdr` is explicitly byte-order sensitive, so packing/field order must remain stable.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_recv.h`
- Purpose/role: 8723B RX descriptor and receive-path declarations. `struct rxreport_8723b` maps hardware RX status words as C bitfields; APIs cover recv-priv init/free, PHY status processing, chip-version read, interface configure, and adapter-info readout.
- Risks/study: C bitfields over hardware descriptors are compiler/endianness sensitive, even though separate LE macro accessors exist elsewhere. Prefer validating against `rtl8723b_xmit.h` descriptor macros and actual packing assumptions before relying on direct struct layout.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_rf.h`
- Purpose/role: 8723B RF6052-specific RF configuration entry points: `PHY_RF6052_Config8723B` and `PHY_RF6052SetBandwidth8723B`.
- Risks/study: tiny interface, but it is the actual RF backend behind channel-width changes. Study with `hal_phy_cfg.h` and `rtw_rf.h` to confirm enum/value mapping.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_spec.h`
- Purpose/role: 8723B register map and interrupt-bit definitions. It names MAC/PCIe/SDIO register offsets (`REG_HIMR0_8723B`, `REG_RXDMA_CONTROL_8723B`, `REG_PCIE_HRPWM_8723B`, etc.), queue/register feature bits, efuse offsets, and IMR/ISR mask bits.
- Risks/study: this is raw hardware specification encoded as macros, so wrong edits become silent register corruption. Use it as the authoritative namespace for MMIO/SDIO register access, especially in power/interrupt paths.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtl8723b_xmit.h`
- Purpose/role: 8723B transmit descriptor ABI plus SDIO transmit entry points. It defines queue select values, many descriptor bit positions, `struct txdesc_8723b`, RX/TX status access macros using LE bit extractors, rate codes, and functions such as `rtl8723b_update_txdesc`, `rtl8723bs_hal_xmit`, `rtl8723bs_xmit_thread`, `BWMapping_8723B`, `SCMapping_8723B`.
- Risks/study: this header mixes C bitfield structs and explicit bit-manipulation macros for the same hardware format; the macro path is safer for layout portability. Changes here affect DMA descriptors directly, so checksum, ownership, queue select, and rate fields must be treated as hardware ABI.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ap.h`
- Purpose/role: AP-mode control surface: beacon updates, STA admission/keying, ACL management, BSS start/restore, station bookkeeping, and AP mode start/stop.
- Risks/study: visible syntax/layout issue: the include guard closes before `void update_bmc_sta(struct adapter *padapter);`, leaving that declaration outside the guard and exposed to multiple inclusion effects. AP-mode changes should also be reviewed against `sta_info.h`, `rtw_mlme_ext.h`, and security helpers.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_btcoex.h`
- Purpose/role: small Bluetooth coexistence interface. Defines packet-class IDs (`PACKET_DHCP`, `PACKET_ARP`, `PACKET_EAPOL`) and notification hooks for media status, halt, aggregated-packet rejection, and LPS transitions.
- Risks/study: minimal surface, but these hooks alter power-save and traffic policy based on BT coexistence needs. Study with firmware H2C BT commands and power-control code before changing call sites.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_byteorder.h`
- Purpose/role: endian-selection shim that includes Linux little- or big-endian helpers based on `__LITTLE_ENDIAN`.
- Risks/study: simple, but all descriptor and frame macros depend on correct byteorder definitions. Keep it boring; any custom logic here would have broad blast radius.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_cmd.h`
- Purpose/role: host command/event subsystem definitions. Important symbols are `struct cmd_obj`, `struct cmd_priv`, `struct evt_priv`, command/event buffer sizing, C2H header layouts, many H2C parameter structs (`joinbss_parm`, `setkey_parm`, `sitesurvey_parm`, etc.), work-item IDs, and public APIs for queueing commands and running `rtw_cmd_thread`.
- Risks/study: this is a central ABI between MLME/control logic and firmware/HAL; many structs are serialized into command buffers. `struct c2h_evt_hdr` uses bitfields inside `u8`, which is layout-sensitive, so prefer verifying actual parsing code when adjusting C2H formats.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_eeprom.h`
- Purpose/role: EEPROM/efuse persistent-data definitions. It provides EEPROM opcodes, customer IDs, and `struct eeprom_priv`, which stores MAC address, channel plan, customer ID, raw EEPROM shadow, voltage/RF gain settings, and SDIO CIS/OCR data.
- Risks/study: many fields reflect boot-time hardware identity and calibration, so this struct is effectively shared state across HAL, regulatory, and netdev setup. Customer-ID translation logic likely lives elsewhere; avoid changing enum values unless all mapping code is audited.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_efuse.h`
- Purpose/role: efuse access/shadowing API and data structures. It defines efuse type/query IDs, header helpers (`EXT_HEADER`, `ALL_WORDS_DISABLED`), `struct pgpkt_struct`, `struct efuse_hal`, and functions for byte reads, shadow map updates, and loading PG/MAC data from files.
- Risks/study: efuse handling is calibration/configuration-critical and size-constrained. The split between real/fake Wi-Fi and BT efuse maps suggests test or file-backed override paths; verify which paths are compiled and used before changing storage sizes.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_event.h`
- Purpose/role: firmware/driver event payload definitions for scan/join/STA/WMM notifications. It declares event structs like `survey_event`, `joinbss_event`, `stassoc_event`, callback descriptor `struct fwevent`, and small queue helpers for network/event nodes.
- Risks/study: event structs are message payload ABI shared with event handlers in MLME/ext code. Keep field sizes stable, especially MAC/cam-id/reason layouts.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ht.h`
- Purpose/role: HT capability/state definitions used per station/BSS. `struct ht_priv` tracks AMPDU/AMSDU, SGI, coexistence, LDPC/STBC/beamforming capabilities, and cached `ieee80211_ht_cap`; helper macros extract/set HT capability bits.
- Risks/study: this header is state-centric rather than algorithmic, so correctness depends on consistent updates from association and beacon parsing. Study with `wifi.h` HT element structs and MLME-EXT handlers when changing bit semantics.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_io.h`
- Purpose/role: generic register/bus I/O abstraction. `_io_ops` defines read/write callbacks for scalar, memory, interrupt, and port I/O; `struct intf_hdl` and `struct io_priv` attach these ops to an adapter; public helpers expose `rtw_read{8,16,32}`/`rtw_write*` and `rtw_init_io_priv`.
- Risks/study: this is the choke point for SDIO/MMIO access and error accounting (`rtw_inc_and_chk_continual_io_error`). Any contract change here fans out to all hardware access paths.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_ioctl_set.h`
- Purpose/role: high-level set/connect ioctl helper prototypes for auth, WEP, disassociate, scan, infrastructure mode, SSID/BSSID connect, join, and current-rate query.
- Risks/study: small API surface, but it mediates user-requested state changes into MLME/security commands. Keep semantics aligned with `rtw_mlme.h` and `rtw_cmd.h`.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme.h`
- Purpose/role: core MLME state and event API. It defines firmware-state flags, scan/roam constants, `struct mlme_priv`, link-detect/scan control structures, hostapd integration, numerous event callbacks, scan/association timers, IE caches, roaming helpers, and security/HT update entry points.
- Risks/study: `mlme_priv` is highly shared state with explicit locking rules documented in comments; violating lock ordering can deadlock. Roaming, scan-deny, association buffers, and beacon/P2P/WPS IE ownership are the main study points before modifying lifecycle code.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme_ext.h`
- Purpose/role: lower-level MLME extension layer that drives frame exchange, site survey, association/auth state machines, channel plans, and CAM/key programming. Important structures are `mlme_ext_info`, `mlme_ext_priv`, `ss_res`, `rt_channel_plan*`, plus a large set of management-frame issue/handler functions and H2C command handlers.
- Risks/study: this header bridges parsed 802.11 state with hardware/firmware actions, so it has broad coupling to `wifi.h`, `rtw_cmd.h`, and HAL. Large enum/macro spaces here are effectively protocol-state ABI; review scan timers, channel-plan validity, and CAM management carefully.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_pwrctrl.h`
- Purpose/role: driver power-management state machine definitions for IPS/LPS/autosuspend/WoWLAN. It defines power-state bits, RF-off levels, deny reasons, `struct pwrctrl_priv`, and APIs for task-alive registration, CPWM/RPWM handling, IPS/LPS entry/exit, PS-mode setting, and wakeup/deny controls.
- Risks/study: this is heavily stateful and concurrency-sensitive; fields like `ps_deny`, `bips_processing`, `cpwm`/`rpwm`, and timers coordinate firmware and OS power transitions. Changes should be audited against command, xmit, and BT coexistence paths.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_qos.h`
- Purpose/role: minimal QoS state holder with `struct qos_priv { unsigned int qos_option; }`.
- Risks/study: intentionally tiny, but it is threaded through MLME/STA state, so replacing it with richer state would ripple widely. Current semantics are opaque bitmask-only.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_recv.h`
- Purpose/role: common receive-path framework: reorder control, per-packet PHY metadata, RX attributes, receive buffers/frames, recv-private state, and queue/timer helpers. Key types are `struct recv_reorder_ctrl`, `struct rx_pkt_attrib`, `struct recv_priv`, `union recv_frame`, and public allocation/enqueue/entry APIs.
- Risks/study: this file encodes buffer ownership and in-place pointer arithmetic (`recvframe_pull`, `recvframe_put`, `recvframe_pull_tail`), so length/accounting bugs can corrupt frames. Reordering logic (`SN_LESS`, `REORDER_WAIT_TIME`) is central for AMPDU behavior and should be traced with STA-specific reorder state.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_rf.h`
- Purpose/role: RF/common PHY constants: PHY type IDs, rate count, slot-time values, channel-plan sizing, regulatory-class layout, capability bits, and channel-width/offset enums.
- Risks/study: mostly shared constants, but values like `MAX_CHANNEL_NUM` and `enum channel_width` underpin scan/channel code across the stack. Keep aligned with the 2.4 GHz-only assumptions visible here.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_security.h`
- Purpose/role: software security/encryption framework. It defines encryption IDs, `struct security_priv`, PN/key unions, PMKID cache entries, MIC/AES/TKIP/WEP helpers, and utility macros like `GET_ENCRY_ALGO`, `SET_ICE_IV_LEN`, `GET_TKIP_PN`.
- Risks/study: this code manages protocol keys, replay counters, and software crypto fallback, so field semantics are security-critical. Flexible state for group/unicast/BIP keys and TKIP countermeasures should be audited together with MLME and CAM programming before changes.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_version.h`
- Purpose/role: static version strings: `DRIVERVERSION` and `BTCOEXVERSION`.
- Risks/study: informational only, but can be used in logs or support tooling. No behavioral impact visible here.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_wifi_regd.h`
- Purpose/role: regulatory-domain integration hooks for cfg80211: `rtw_regd_init` and `rtw_reg_notifier`.
- Risks/study: tiny public surface, but correctness depends on cfg80211 regulatory callbacks and the channel-plan machinery elsewhere. Study alongside `rtw_mlme_ext.h` and EEPROM channel-plan fields.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_xmit.h`
- Purpose/role: common transmit framework and buffer/descriptor plumbing. It defines xmit buffers/frames, packet attributes, per-STA queues, submit/wait context, xmit-private state, IV-construction macros (`WEP_IV`, `TKIP_IV`, `AES_IV`), and APIs for frame allocation/coalescing/classification/queueing/threading.
- Risks/study: this is a high-coupling data-plane header; packet attribute correctness feeds directly into descriptor generation in chip-specific code. Buffer ownership, synchronous submit contexts, and sleeping-STA delivery queues are the main study areas before editing.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_hal.h`
- Purpose/role: SDIO HAL entry points: interrupt ISR/DPC and `rtw_set_hal_ops` adapter initialization.
- Risks/study: small but important integration seam; `rtw_set_hal_ops` likely wires the generic HAL API from `hal_intf.h` to SDIO/8723BS implementations. Confirm sequencing during adapter bring-up.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops.h`
- Purpose/role: SDIO bus-operation declarations layered on `sdio_ops_linux.h`. It exports interface-op setup, CMD52/local register helpers, local block read/write, interrupt setup/enable/disable, IPS status query, and TX buffer status queries.
- Risks/study: these APIs sit between generic I/O ops and hardware-specific SDIO register access, so address-space and interrupt-mask correctness are critical. Study together with `rtw_io.h`, `rtl8723b_spec.h`, and `hal_sdio.h`.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sdio_ops_linux.h`
- Purpose/role: Linux-specific SDIO primitive operations. It defines SDIO error sentinel values and prototypes for CMD52 accessors, scalar/block read-write helpers, and IRQ-thread handle registration.
- Risks/study: these functions likely run in tight hardware paths and must follow Linux SDIO host locking rules. Error sentinel constants imply callers may treat failed reads as data, so error propagation should be reviewed carefully.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/sta_info.h`
- Purpose/role: per-station and station-table state for AP/STA operation. Key types are `struct sta_info`, `struct sta_priv`, ACL structures, stats, RSSI tracking, per-STA xmit/recv state, HT/QoS/security capability fields, and allocation/lookup/free APIs.
- Risks/study: this is shared mutable state across data, MLME, security, and AP code. `NUM_STA` is only 32 here, so table sizing, MACID/AID mapping, and bitmap logic are fixed constraints that must stay consistent with firmware/HAL limits.

## `sources/bpf-next/drivers/staging/rtl8723bs/include/wifi.h`
- Purpose/role: low-level 802.11 frame/control definitions used by the driver. It provides frame subtype constants, bit twiddling macros for headers/sequence/QoS fields, address derivation helpers (`get_da`, `get_sa`, `get_hdr_bssid`), HT/WMM frame element structs, P2P state enums, and regulatory structs.
- Risks/study: many macros write directly through casted `__le16 *` pointers and assume exact header offsets, so alignment/endian correctness matters. This header underpins parsing/construction across TX, RX, and MLME, making it one of the highest-blast-radius files in the subset.
