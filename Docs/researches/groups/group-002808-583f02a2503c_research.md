## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/regulatory.h`
- Declares the firmware-runtime regulatory data model and BIOS/UEFI-facing helpers: SAR (`iwl_sar_profile`, `iwl_sar_profile_chain`), GEO (`iwl_geo_profile`, `iwl_geo_profile_band`), PPAG (`iwl_ppag_chain`), TAS (`iwl_tas_data`, `iwl_tas_selection_data`), DSM enums/bitmaps, and DSBR/PHY-filter helpers. Key constants define profile counts, chain counts, subband counts, approval masks, and value bounds.
- Integrates directly with `struct iwl_fw_runtime` and `struct iwl_trans`; consumers fill runtime caches via `iwl_bios_get_*()` and later derive FW tables with `iwl_sar_fill_profile()` / `iwl_sar_geo_fill_table()`. Risks/study points: revision-dependent table layouts are normalized into “max revision” in-memory forms, `iwl_bios_get_ppag_flags()` changes behavior at BIOS rev 4, and `iwl_bios_setup_step()` silently gates DSBR handling to integrated `>= BZ` devices.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/rs.c`
- Implements small exported rate-formatting utilities for firmware rate values: `iwl_fw_rate_idx_to_plcp()`, `iwl_rate_mcs()`, `iwl_rs_pretty_ant()`, `iwl_rs_pretty_bw()`, `rs_pretty_print_rate()`, and `iwl_he_is_sgi()`. Static tables map legacy firmware indices to PLCP codes, Mbps strings, MCS text, antenna names, and bandwidth labels.
- This is formatting/diagnostic glue used by higher layers and debug paths rather than control logic. Risks/study points: array lookups assume valid caller indices except for antenna/BW prettifiers, `rate_mcs` has one more entry than `fw_rate_idx_to_plcp`, and HE SGI detection is deliberately narrow to SU/EXT_SU + exact GI/LTF combination.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/runtime.h`
- Defines `struct iwl_fw_runtime`, the central mutable state for loaded firmware: transport/fw pointers, paging DB, shared-memory config, dump worker state, SAR/GEO/PPAG/SGOM/UATS/DSM regulatory caches, PHY filters, timestamping, and optional debugfs/TPC fields. Also defines runtime ops hooks and the shared-memory config structs.
- This header is the integration nexus between transport, debug, paging, BIOS/UEFI regulatory loading, and firmware command execution. Risks/study points: many fields are conditionally compiled (`CONFIG_IWLWIFI_DEBUGFS`, `CONFIG_ACPI`, `CONFIG_EFI`), `iwl_fw_runtime_free()` must cancel all delayed work and free D3 debug state, and regulatory arrays are fixed-size caches sized by constants from `fw/regulatory.h`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/smem.c`
- Queries firmware for shared-memory layout and stores it into `fwrt->smem_cfg`. There are two parsers: legacy `iwl_parse_shared_mem()` for older layouts and `iwl_parse_shared_mem_22000()` for newer multi-LMAC notifications, with API-version checks for `rxfifo2_control_size`.
- Depends on firmware capability bits, command IDs (`SHARED_MEM_CFG` vs wide `SHARED_MEM_CFG_CMD`), `iwl_trans_send_cmd()`, and `iwl_rx_packet_payload_len()`. Risks/study points: parser choice is based on `device_family`, the 22000 path explicitly rejects too many advertised LMACs, and extended shared-memory fields are only valid when the FW capability is set.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.c`
- Implements EFI variable access and nearly all UEFI-backed platform configuration ingestion: PNVM/reduced-power packages, STEP, SGOM, UATS/UNEB, SAR/geo/PPAG/TAS tables, SPLC/MCC/ECKV/WBEM, DSM cache loading, puncturing, DSBR, and PHY filter loading. Core helpers are `iwl_uefi_get_variable()` and the size-validating wrappers.
- This is a major bridge from firmware runtime state to platform BIOS policy, heavily populating `iwl_fw_runtime` caches defined in `runtime.h`/`regulatory.h`. Risks/study points: revision and exact-size checks are strict; some getters return `-EINVAL` even for “not found” cases after wrapper normalization; DSM caches are loaded once and only marked valid after full table validation; SGOM sanitizes nibble-encoded geo-profile indices against `geo_num_profiles`; `iwl_uefi_get_tas_table()` returns `enabled` as its success value rather than pure `0/-errno`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/uefi.h`
- Declares UEFI variable names, revision constants, layout structs for all UEFI tables, size macros for revision-specific packed payloads, puncturing/WBEM masks, and the EFI/non-EFI API surface. The structures encode the on-wire ABI the parser in `uefi.c` trusts.
- Integration role is ABI definition plus build-time fallback layer: under `CONFIG_EFI`, real functions are declared; otherwise inline stubs return `-ENOENT`, `-EOPNOTSUPP`, or benign defaults. Risks/study points: many size macros are hand-derived from packed layouts rather than `sizeof()`, comments note kernel-version sensitivity for EFI features, and callers must handle the stub semantics correctly on non-EFI builds.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-agn-hw.h`
- Pure hardware-constant header for older AGN/DVM-era memory windows, retry defaults, TX power limits, EEPROM/OTP sizes, and queue counts. It also provides RTC instruction/data ranges for AGN and “60” families.
- Used during firmware image validation/loading and low-level legacy hardware handling. Risks/study points: these constants are intentionally hardware-only and older-generation-specific; `iwl-drv.c` uses the RTC bounds when placing v1/v2 firmware sections, so mismatched use outside legacy paths would be incorrect.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-config.h`
- Defines device taxonomy and configuration schema: device families, LED/NVM enums, antenna masks, API/core translation helpers, HT/thermal/EEPROM/base-parameter structures, MAC config, RF config, device matching info, and a long set of external config/name declarations for supported parts.
- This is the primary compile-time hardware-description contract consumed by transport, firmware selection, and opmode startup. Risks/study points: config is split between family-level (`iwl_family_base_params`), MAC-level (`iwl_mac_cfg`), and RF-level (`iwl_rf_cfg`) data; firmware API compatibility can come from either MAC or RF ranges; many behavior flags are packed bitfields, so reading call sites matters for semantics.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-csr.h`
- Large register-definition header for CSR/HBUS/SHR access, interrupt bits, reset/power-control flags, EEPROM/OTP access, MSIX causes, HW revision decoding, and MAC-address CSR locations. It documents access rules: CSR via plain PCI read/write, HBUS via NIC-access-grab, SHR through indirect PCIEX control/data.
- Integration role is low-level register ABI for transport and debug code. Risks/study points: comments encode important operational constraints, not just naming; newer families repurpose init/reset flags (`BZ` path), and many derived macros such as `CSR_HW_RFID_TYPE()` or `CSR_ADDR_BASE(trans)` are central to firmware-name generation and hardware matching.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-dbg-tlv.c`
- Implements firmware debug-INI TLV ingestion, validation, storage, lifetime management, DRAM buffer allocation/application, config writes, periodic-trigger timers, trigger merge/override policy, and time-point dispatch. Key entry points are `iwl_dbg_tlv_alloc()`, `iwl_dbg_tlv_init_cfg()`, `_iwl_dbg_tlv_time_point()`, and `iwl_dbg_tlv_free()`.
- This is the runtime engine behind modern FW debug flows, tightly coupling TLV metadata from firmware/binaries to transport debug state, DMA memory, and host commands. Risks/study points: version gating is per TLV type; region/trigger IDs and policies are heavily validated; DRAM allocation behavior changes by device family and capability bits; periodic triggers enforce a 100 ms minimum; time-point handling can set `restart_required` based on family and trigger reset mode.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-dbg-tlv.h`
- Declares the debug-TLV node/list structures, per-time-point containers, the minimal trigger-timepoint payload union, and the public init/load/free/time-point APIs. It also provides sync/async inline wrappers over `_iwl_dbg_tlv_time_point()`.
- Serves as the shared contract between firmware-runtime code, firmware loader, and transport debug machinery. Risks/study points: the data model is intentionally generic and list-based, so most semantics live in `iwl-dbg-tlv.c`; callers must only use the time-point APIs when debug-INI is actually valid.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.c`
- Implements the concrete logging backends declared in `iwl-debug.h`: warn/info/crit wrappers via `__iwl_fn`, `__iwl_err()` with mode-sensitive printing and tracing, and `__iwl_dbg()` for debug-level/ratelimited printk plus tracing.
- Integration role is dual-path observability: kernel log emission and `trace_iwlwifi_*` tracepoint emission. Risks/study points: `IWL_ERR_MODE_TRACE_ONLY` skips device logging but still traces; debug printk output is compiled out unless `CONFIG_IWLWIFI_DEBUG`, while tracing can remain active under device tracing.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-debug.h`
- Provides the logging macro layer, debug-level bit assignments, newline-enforcing compile-time checks, ratelimited variants, hex-dump helpers, and public prototypes for the underlying emitters. `iwl_have_debug_level()` gates debug logging off module parameters when enabled.
- This header is used pervasively across the driver and encodes the expected logging style. Risks/study points: format strings must be compile-time strings ending in `\n` due to `CHECK_FOR_NEWLINE`, debug macros degrade to trace-only or no-op depending on config, and error/debug classification is done through bitmasks rather than separate APIs.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-data.h`
- Defines trace events for raw TX TB payload capture (`iwlwifi_dev_tx_tb`) and RX payload tail capture (`iwlwifi_dev_rx_data`). Payload copying is conditional on `iwl_trace_data(skb)` for TX and `start < len` for RX.
- Integration role is structured binary data tracing complementary to message logging. Risks/study points: these events can copy arbitrary frame bytes into trace buffers, but TX intentionally suppresses “important”/EAPOL-like data through `iwl_trace_data()` logic defined elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-io.h`
- Declares tracepoints for CSR/PRPH IO reads and writes, IRQ/MSIX observation, and ICT reads. Events capture offsets, values, and selected interrupt metadata (`inta_fh`, `inta_hw`, default-vector flag).
- This is low-level transport observability useful for register sequencing and interrupt debugging. Risks/study points: trace formats expose raw addresses/values, and the MSIX event assumes `msix_entry->entry` is the interesting stable identifier.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-iwlwifi.h`
- Declares higher-level device tracepoints for host commands, RX packets, TX descriptors/frame fragments, and uCode event log records. It serializes hcmd headers plus TB payloads, and TX tracing splits `buf0` from the rest of the skb based on `hdr_len`/`iwl_trace_data()`.
- Integration role is protocol-aware tracing above raw IO. Risks/study points: hcmd assembly walks `IWL_MAX_CMD_TBS_PER_TFD`, RX stores a WIDE_ID plus captured bytes, and TX may capture frame payload beyond headers unless `iwl_trace_data()` suppresses it.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-msg.h`
- Defines message-oriented trace events: one shared event class for err/warn/info/crit carrying formatted strings, plus a dedicated `iwlwifi_dbg` event including debug level and function name.
- This is the tracing side of the normal logging subsystem. Risks/study points: messages are serialized from `va_format`, so trace consumers see post-format strings rather than structured arguments; `MAX_MSG_LEN` is defined but unused in this header.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-ucode.h`
- Adds trace events for firmware/uCode event-log streaming: continuous event records and wrap notifications. Payload is minimal and mirrors FW log fields (`time`, `data`, `ev`, wrap counters).
- Integration role is specialized firmware-event observability separate from generic RX/IO tracing. Risks/study points: format strings assume the FW event ABI shape and are primarily for operator/debug consumption rather than programmatic parsing.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.c`
- Materializes tracepoints by defining `CREATE_TRACE_POINTS`, exports selected tracepoint symbols, and implements `__trace_iwlwifi_dev_rx()`, which splits RX tracing into header-limited and tail-data events using `iwl_rx_trace_len()`.
- Integration role is the compilation unit that binds the trace headers into real tracepoints. Risks/study points: the `__CHECKER__` guard avoids sparse issues, and RX tracing deliberately emits a second event only when the header-only trace length is shorter than the total packet.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-devtrace.h`
- Central trace header: defines `iwl_trace_data()` to suppress sensitive/important TX payload tracing, `iwl_rx_trace_len()` to trim RX MPDU captures to header-only for data frames, includes all trace subheaders, and provides no-op trace macro fallbacks when device tracing is disabled.
- Integration role is the policy layer for all tracepoint families. Risks/study points: EAPOL detection is heuristic and explicitly allowed to have false positives, RX trimming depends on `trans->conf.rx_mpdu_cmd` and `rx_mpdu_cmd_hdr_size`, and compile-time stubbing replaces tracepoint definitions entirely when tracing is off.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.c`
- Implements the core driver lifecycle: module init/exit, opmode registration table, firmware naming and async loading, old/TLV firmware parsing, firmware-section allocation, debug TLV ingestion during parse, opmode startup/shutdown, and shared module parameter definitions. Key entry points are `iwl_drv_start()`, `iwl_drv_stop()`, `iwl_opmode_register()`, `iwl_opmode_deregister()`, and the async `iwl_req_fw_callback()`.
- This is the top-level orchestrator connecting PCI/transport discovery, hardware config (`iwl-config.h`, `iwl-csr.h`), firmware ABI parsing, debug infrastructure, and opmode launch (`iwldvm`/`iwlmvm`/`iwlmld`). Risks/study points: firmware API/core compatibility logic is nontrivial; callback cleanup paths are delicate because `device_release_driver()` can free `drv`; debug TLV loading is mixed into firmware parsing; Wi-Fi 7 switches opmode based on device family/RF type; and module parameters directly affect debug domains, restart policy, power, 11n/11ax/11be behavior, and firmware selection flow.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-drv.h`
- Declares the bus-agnostic driver API (`iwl_drv_start/stop`), firmware-name helper, Wi-Fi 7 capability helper, radio-config bit macros for NVM parsing, export-symbol policy macros, and KUnit visibility helpers. The doc block summarizes the intended init flow across bus layer, driver, firmware load, and opmode startup.
- Integration role is small but foundational: transport code calls into this API, and modular builds depend on `IWL_EXPORT_SYMBOL`. Risks/study points: symbol export behavior changes with `CONFIG_IWLWIFI_OPMODE_MODULAR`, and the header’s flow documentation is useful context for reading `iwl-drv.c` because many callbacks and async transitions otherwise look indirect.
