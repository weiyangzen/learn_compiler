## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.c`
- Purpose: implements the `bnxt` driver's `ethtool_ops`, covering coalescing, rings/channels, stats/strings, RSS, RX classifier rules, link/FEC/pause/EEE, module EEPROM, self-tests, dumps, NVM flashing, and PTP-facing ethtool hooks.
- Important symbols/config: `bnxt_ethtool_ops`; large stat descriptor tables (`bnxt_port_stats_arr`, `bnxt_port_stats_ext_arr`, per-ring stat string arrays); link-mode translation tables (`bnxt_link_modes`, media/speed enums); firmware/NVM helpers like `bnxt_flash_nvram()`, `bnxt_flash_package_from_fw_obj()`, `bnxt_hwrm_firmware_reset()`.
- Dependencies: heavily uses `bnxt.h`, `bnxt_hwrm.h`, `bnxt_ptp.h`, `bnxt_gso.h`, `bnxt_nvm_defs.h`, `bnxt_fw_hdr.h`, kernel ethtool/netdev APIs, firmware loader, CRC32, PTP, and HWRM request/response structures from `linux/bnxt/hsi.h`.
- Integration role: this is the control-plane surface for userspace; many setters close/reopen the NIC or push HWRM commands, and several features are gated by chip generation, PF/VF role, firmware caps, or interface-up state.
- Risks: string/stat count coupling must stay exact; many paths mutate live device state and rely on reopen success; filter/RSS context code mixes RCU lookups with firmware object lifetime; NVM flashing/reset logic is high impact and firmware-version dependent; link-mode mapping tables are large and easy to desynchronize from new PHY/media definitions.
- Study notes: follow clusters separately rather than linearly: stats enumeration, RX flow classifier handling, RSS contexts, link/FEC translation, NVM/package install path, then self-test/module/PTP support.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ethtool.h`
- Purpose: small public header for ethtool/NVM helpers shared across the driver.
- Important symbols/config: `struct bnxt_led_cfg`; LED enable macros `BNXT_LED_DFLT_ENA`/`BNXT_LED_DFLT_ENABLES`; reset flag aggregates `BNXT_FW_RESET_AP` and `BNXT_FW_RESET_CHIP`; constants like `BNXT_PXP_REG_LEN`, `BNXT_IP_PROTO_FULL_MASK`, `BNXT_IP_PROTO_WILDCARD`.
- Dependencies: depends on HWRM LED/reset bit definitions from `linux/bnxt/hsi.h` and core driver types from `bnxt.h`.
- Integration role: publishes helpers implemented in `bnxt_ethtool.c` for NVM access, package install, firmware reset, pkg version lookup, and ethtool init/free.
- Risks: contains a duplicated prototype for `bnxt_find_nvram_item()`, which is harmless in C but is maintenance noise; macro-based reset flag composition must track ethtool reset ABI expectations.
- Study notes: use this as the index for which ethtool/NVM helpers are intended cross-file entry points.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_fw_hdr.h`
- Purpose: defines on-disk firmware/microcode header and trailer formats plus Broadcom-specific family/code/media enums used for validation before flashing.
- Important symbols/config: `BNXT_FIRMWARE_BIN_SIGNATURE`, `BNXT_UCODE_TRAILER_SIGNATURE`, `struct bnxt_fw_header`, `struct bnxt_ucode_trailer`, `enum SUPPORTED_FAMILY`, `enum SUPPORTED_CODE`, `enum SUPPORTED_MEDIA`.
- Dependencies: standalone layout header, consumed by firmware flashing logic in `bnxt_ethtool.c`.
- Integration role: gives the driver enough ABI detail to reject wrong-family, wrong-code-type, malformed, or bad-CRC images before NVM writes.
- Risks: these structures are firmware ABI; field size/order changes would break compatibility. Validation code assumes exact enum/code mappings, especially `DEVICE_CUMULUS_FAMILY` and `CODE_*` values.
- Study notes: pair with `bnxt_flash_firmware()` and `bnxt_flash_microcode()` to see how each field is enforced.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.c`
- Purpose: software UDP GSO/USO transmit path for hardware lacking native UDP GSO capability.
- Important symbols/config: `bnxt_sw_udp_gso_xmit()` is the main entry; `bnxt_sw_gso_lhint()` chooses descriptor length hints; uses `BNXT_SW_GSO_LAST`/`BNXT_SW_GSO_MID` state stored in TX buffers and inline-header ring slots.
- Dependencies: kernel TSO/GSO helpers (`tso_start`, `tso_build_hdr`, `tso_dma_map_*`), PCI DMA APIs, TX descriptor helpers/macros from `bnxt.h` and HSI definitions.
- Integration role: segments a UDP GSO skb into multiple normal TX descriptors, writes per-segment inline headers, sets checksum/VLAN/CFA metadata, and relies on normal TX completion/unmap handling.
- Risks: correctness depends on strict descriptor accounting, inline-slot availability, and delayed DMA unmap assignment to the last BD touching each mapped region; misuse would corrupt headers or leak mappings. It also drops the skb on any setup failure rather than falling back.
- Study notes: read alongside `bnxt_gso.h` and TX completion code elsewhere; the comments explain why BD pressure checks alone are insufficient.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_gso.h`
- Purpose: declares the software USO interface and descriptor sizing helpers.
- Important symbols/config: `BNXT_SW_USO_MAX_SEGS` hard-caps software UDP segmentation; `BNXT_SW_USO_MAX_DESCS` documents worst-case descriptor consumption; `bnxt_inline_avail()` and `bnxt_min_tx_desc_cnt()` are inline helpers affecting queue-stop logic and minimum TX ring sizing.
- Dependencies: uses `MAX_SKB_FRAGS`, `netdev_features_t`, and driver ring/flag types from core headers.
- Integration role: ties software USO support into feature negotiation and ring-size validation, notably via `bnxt_set_ringparam()` in `bnxt_ethtool.c`.
- Risks: descriptor math is ABI-sensitive; if TX layout changes, `BNXT_SW_USO_MAX_DESCS` must stay conservative or ring validation becomes unsound.
- Study notes: this header is the contract explaining why non-USO-capable devices need larger TX rings when `NETIF_F_GSO_UDP_L4` is enabled.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.c`
- Purpose: exposes NIC temperature and thermal alarms through Linux hwmon/sysfs, backed by HWRM temperature queries.
- Important symbols/config: `bnxt_hwrm_temp_query()` fetches current temp and threshold support; `bnxt_hwmon_notify_event()` maps firmware thermal async events to hwmon alarm attributes; custom sysfs attrs `temp1_shutdown` and `temp1_shutdown_alarm` expose optional shutdown thresholds.
- Dependencies: hwmon core/sysfs APIs, PCI device ownership, HWRM helpers, and firmware thermal event/threshold bits from HSI.
- Integration role: optional subsystem initialized only when firmware supports temp monitoring; it translates asynchronous firmware thermal state into standard userspace-visible hwmon alarms.
- Risks: threshold support is cached in `bp->fw_cap` and per-device fields; partial firmware support must be handled carefully. Registration is intentionally torn down when access is denied/unsupported.
- Study notes: the visible/read callbacks are simple; the more important behavior is capability probing and event translation.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.h`
- Purpose: conditional interface for hwmon support.
- Important symbols/config: `bnxt_hwmon_notify_event()`, `bnxt_hwmon_uninit()`, `bnxt_hwmon_init()`, with stubbed no-op inline versions when `CONFIG_BNXT_HWMON` is disabled.
- Dependencies: compile-time Kconfig gate only; relies on `struct bnxt`.
- Integration role: keeps callers simple by eliminating `#ifdef` noise in the rest of the driver.
- Risks: none substantial; stubs intentionally discard functionality when the feature is off.
- Study notes: confirms hwmon is optional and can be ignored when tracing non-thermal paths.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.c`
- Purpose: central resource-managed implementation of the BNXT HWRM command transport, including request allocation, ownership, DMA slice allocation, request replacement, send/wait logic, and token tracking for completion.
- Important symbols/config: `struct bnxt_hwrm_ctx` lifecycle via `__hwrm_req_init()`, `hwrm_req_hold()`, `hwrm_req_drop()`, `hwrm_req_dma_slice()`, `hwrm_req_replace()`; send path in `__hwrm_send()`; wait-token helpers `__hwrm_acquire_token()`/`hwrm_update_token()`.
- Dependencies: DMA pool/coherent allocation, BAR MMIO writes, firmware health checks, RCU-protected pending token list, and HSI short-command/HWRM structures.
- Integration role: almost every firmware-facing subsystem in this driver depends on this layer; it hides buffer management and response lifetime rules while enforcing request ownership semantics.
- Risks: this is concurrency- and ABI-critical. Sentinel validation catches misuse but failures indicate software bugs. Timeout/polling behavior, short-command selection, deferred-token handling, and slice allocation rules must stay aligned with firmware semantics.
- Study notes: understand the ownership model first: unheld requests are consumed by `hwrm_req_send()`, held requests must be explicitly dropped. Then study how in-buffer slices differ from external coherent allocations.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwrm.h`
- Purpose: public API and constants for the HWRM transport layer.
- Important symbols/config: `enum bnxt_hwrm_ctx_flags`, `struct bnxt_hwrm_ctx`, `struct bnxt_hwrm_wait_token`, sizing/timeout macros (`BNXT_HWRM_DMA_SIZE`, `BNXT_HWRM_RESP_OFFSET`, `HWRM_CMD_MAX_TIMEOUT`, `HWRM_VALID_BIT_DELAY_USEC`), helpers `bnxt_cfa_hwrm_message()` and `bnxt_kong_hwrm_message()`.
- Dependencies: HSI request IDs/targets, core driver state such as `bp->fw_cap` and max request sizes.
- Integration role: defines the transport contract used throughout the driver, including the `hwrm_req_init()` macro and the special short `HWRM_FUNC_CFG` initializer.
- Risks: the buffer layout macros are tightly coupled to `bnxt_hwrm.c`; changing one without the other would break request/response placement. Channel-routing helpers also affect which mailbox is used.
- Study notes: this header is the quickest way to understand HWRM request memory layout and the distinction between Chimp vs Kong channels.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_nvm_defs.h`
- Purpose: enumerates NVRAM directory item types, extension/attribute bits, and package-log field positions.
- Important symbols/config: `enum bnxt_nvm_directory_type`, `BNX_DIR_ORDINAL_FIRST`, `BNX_DIR_EXT_*`, `BNX_DIR_ATTR_*`, and `enum bnxnvm_pkglog_field_index`.
- Dependencies: consumed mainly by ethtool/NVM flashing and package-version parsing.
- Integration role: gives symbolic names to firmware directory entries used for reads, writes, package install, and executable image classification.
- Risks: these numeric values are firmware ABI; mistakes here would target the wrong NVRAM entry or misparse package logs.
- Study notes: use together with the flashing helpers to map which directory types are executable, package-related, or plain data blobs.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.c`
- Purpose: implements PHC/PTP clock support, RX/TX timestamp configuration, PPS pin handling, and timecounter/refclk management for BNXT hardware.
- Important symbols/config: `bnxt_ptp_init()`, `bnxt_ptp_clear()`, `bnxt_hwtstamp_set()/get()`, `bnxt_ptp_cfg_tstamp_filters()`, `bnxt_ptp_pps_event()`, `bnxt_tx_ts_cmp()`, `bnxt_ptp_ts_aux_work()`, and the static `bnxt_ptp_caps` `ptp_clock_info`.
- Dependencies: PTP kernel APIs, timecounter/cyclecounter, HWRM PTP/MAC/TS queries, PCI/PTM on x86, and driver-specific refclk register mapping.
- Integration role: bridges hardware timestamping to both ethtool (`get_ts_info`, timestamp stats) and socket timestamping; supports two clock models, direct RTC-backed mode and timecounter-based mode, depending on hardware.
- Risks: heavy synchronization around `ptp_lock`, TX timestamp ring bookkeeping, and firmware reset interactions. Refclk extension from 32b to 48b and periodic overflow handling are subtle and easy to break.
- Study notes: separate the code into four concerns: clock read/adjust/set, HWTSTAMP filter programming, TX timestamp completion workflow, and PPS/pin configuration.

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_ptp.h`
- Purpose: declares the BNXT PTP state structure, constants, inline conversion helpers, and public PTP entry points.
- Important symbols/config: `struct bnxt_ptp_cfg`, `struct bnxt_ptp_tx_req`, `struct bnxt_pps`, `struct bnxt_ptp_stats`; timing constants like `BNXT_PTP_DFLT_TX_TMO`, `BNXT_HI_TIMER_SHIFT`; helper macros for PPS event decoding and TX timestamp ring progression.
- Dependencies: kernel PTP/timecounter headers plus core driver types.
- Integration role: defines the persistent PTP state shared by datapath, async event handling, and ethtool/timestamp control paths.
- Risks: state fields are concurrency-sensitive (`tx_avail`, `txts_prod/cons`, `old_time`, `ptp_lock`); inline `bnxt_extend_cycles_32b_to_48b()` assumes regular refresh of `old_time`.
- Study notes: read this before `bnxt_ptp.c`; it explains the driver’s timestamp ring model and the two-stage cycle-to-time conversion helpers.
