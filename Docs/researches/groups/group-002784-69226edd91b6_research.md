## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.c`
- Purpose: chip/backplane discovery and low-level core control for brcmfmac, including SB vs AI/AXI enumeration, core reset/disable paths, RAM sizing, passive/active transitions, and save-restore capability detection.
- Important symbols: `struct brcmf_chip_priv` owns bus ops/context and the discovered core list; `struct brcmf_core_priv` extends public core metadata with `wrapbase`; `brcmf_chip_attach()` drives `prepare -> recognition -> setup`; `brcmf_chip_recognition()` selects SB/AI handlers and enumerates cores; `brcmf_chip_get_raminfo()` derives `ramsize/rambase/srsize`.
- Enumeration/configuration details: SB chips are hardcoded around BCM4329 addresses; AI chips are parsed from DMP EROM via `brcmf_chip_dmp_erom_scan()` and descriptor helpers. `brcmf_chip_tcm_rambase()` is a large chip-ID switch and is critical for CR4/CA7 RAM mapping.
- Dependencies: relies on bus callbacks in `brcmf_buscore_ops`, kernel BCMA/SSB register definitions, chipcommon register layout/macros, and external helpers like `brcmf_chip_get_core()`, `brcmf_chip_get_d11core()`, and logging from `debug.h`.
- Integration role: this is the abstraction layer between transport-specific MMIO access and higher-level firmware loading/bring-up. `common.c` uses `brcmf_chip_name()`, and bus code is expected to provide `read32/write32/reset/setup/activate`.
- Risks/study notes: many paths are chip/revision-specific and depend on exact register semantics; EROM parsing silently skips malformed components in some cases; incorrect `rambase` tables or reset ordering would break firmware boot; passive-mode handling differs materially between CM3, CR4, and CA7 and is worth tracing alongside bus-specific activation.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.h`
- Purpose: public chip/core API and the transport callback contract used by `chip.c`.
- Important symbols: `struct brcmf_chip` exposes chip identity, ChipCommon/PMU capabilities, and RAM metadata; `struct brcmf_core` exposes core ID/revision/base; `struct brcmf_buscore_ops` defines MMIO access and lifecycle hooks.
- Dependencies: `CORE_CC_REG()` assumes `struct chipcregs` from included chipcommon headers; the API is consumed by bus implementations and firmware-loading code.
- Integration role: isolates higher layers from internal `*_priv` structures while letting bus code instantiate chip state via `brcmf_chip_attach()` and manage runtime reset/passive/active transitions.
- Risks/study notes: header comments say `@active` but the callback field is named `activate`; public API depends on callers understanding that `rambase` is only meaningful on some ARM-core families.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.c`
- Purpose: module-level common initialization and pre-init firmware setup, including module parameters, platform data hookup, blob downloads, MAC selection, revision discovery, and driver entry/exit.
- Important symbols: module params such as `txglomsz`, `debug`, `feature_disable`, `alternative_fw_path`, `roamoff`, `iapp`; `brcmf_c_preinit_dcmds()` performs most firmware-side setup; blob helpers `brcmf_c_process_clm_blob()`, `brcmf_c_process_txcap_blob()`, and `brcmf_c_process_cal_blob()` stream firmware assets via chunked `iovar` downloads.
- Dependencies: uses firmware I/O helpers from `fwil.*`, bus blob retrieval (`brcmf_bus_get_blob`), platform/DMI/OF/ACPI probing from `of.h` and `common.h`, chip naming from `chip.h`, and core init/exit from `core.c`.
- Integration role: bridges static module configuration and per-device runtime behavior. It initializes global firmware path policy and populates per-device `brcmf_mp_device` settings that later influence attach, feature gating, bus behavior, and firmware file selection.
- Risks/study notes: `brcmf_c_preinit_dcmds()` is long and sequencing-sensitive; failures after partial setup return immediately. The default-MAC replacement logic protects against template NVRAM collisions but changes device identity. Blob download status is partly firmware-defined and converted to generic `-EIO`, which can hide firmware-specific causes.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.h`
- Purpose: declarations for common module parameters, per-device configuration, and pre-init helpers.
- Important symbols: `struct brcmf_mp_global_t` holds only alternate firmware path; `struct brcmf_mp_device` carries runtime knobs like P2P enable, feature mask, flow-control mode, roamoff, IAPP toggle, board metadata, optional calibration blob, and bus-specific SDIO settings.
- Dependencies: includes Linux platform-data definition `linux/platform_data/brcmfmac.h` and `fwil_types.h`; optional DMI/ACPI probe hooks collapse to no-ops when configs are disabled.
- Integration role: shared contract between `common.c`, bus code, firmware selection, and cfg80211 setup.
- Risks/study notes: comments mention “Only SDIO at the mmoment”, matching the visible union shape; future buses would have to extend this ABI carefully.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/commonring.c`
- Purpose: generic producer/consumer ring management for shared-memory/doorbell style transports.
- Important symbols: callback registration via `brcmf_commonring_register_cb()`, ring initialization via `brcmf_commonring_config()`, writer reservation APIs, `write_complete()/write_cancel()`, and reader APIs `get_read_ptr()/read_complete()`.
- Dependencies: operates on `struct brcmf_commonring` from `commonring.h`; depends on transport-specific callbacks to synchronize local pointers with device-visible read/write pointers.
- Integration role: provides reusable ring mechanics for message-buffer based buses without embedding bus-specific MMIO logic.
- Risks/study notes: free-space policy always reserves one entry to distinguish full vs empty; `write_cancel()` assumes cancellations do not wrap more than once; raw pointer arithmetic on `void *buf_addr` relies on compiler extensions common in kernel builds.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/commonring.h`
- Purpose: ring buffer state structure and API for `commonring.c`.
- Important symbols: `struct brcmf_commonring` stores local ring pointers, buffer metadata, synchronization callbacks, a spinlock, fullness hysteresis flag, and `outstanding_tx`.
- Dependencies: meant for transport code that can provide pointer update/write and doorbell callbacks.
- Integration role: shared ring abstraction likely used by msgbuf-style buses; the macros `brcmf_commonring_n_items()` and `brcmf_commonring_len_item()` expose lightweight geometry access.
- Risks/study notes: `outstanding_tx` is declared here but unused in the visible implementation, so users of the struct may maintain additional invariants outside this file.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.c`
- Purpose: central driver lifecycle and netdev glue: interface creation/removal, TX/RX paths, monitor/P2P netdev modes, bus bring-up/teardown, offload maintenance, debugfs hooks, and notifier handling.
- Important symbols: `brcmf_bus_started()` sequences attach of primary interface, preinit dcmds, feature detection, protocol init, cfg80211 attach, netdev registration, notifiers, and debugfs; `brcmf_add_if()/brcmf_remove_interface()` manage firmware-interface to netdev objects; `brcmf_netdev_start_xmit()` is the main Ethernet TX path.
- Dependencies: heavy coupling to cfg80211, proto, feature, firmware-event, P2P, bus, fwvid, fwil, and Linux netdevice/notifier APIs. Uses module settings from `common.h`.
- Integration role: this is the main orchestrator between transport-specific bus code and Linux networking/cfg80211 surfaces. It also mediates firmware crash/reset handling through scheduled bus reset work.
- Risks/study notes: several behaviors are intentionally defensive, such as filtering IAPP ADD frames to prevent firmware-induced disassociation, headroom expansion before TX, and timeout tracking for 802.1X frames. Error unwinding in `brcmf_bus_started()` is multi-stage and worth tracing carefully for ownership/lifetime assumptions.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/core.h`
- Purpose: primary driver-wide types and public core-layer API.
- Important symbols: `struct brcmf_pub` is the driver instance, aggregating bus/proto/wiphy/config state, interface tables, reorder flows, feature/quirk flags, revision info, reset work, and vendor-specific fwvid hooks; `struct brcmf_if` models a firmware interface plus netdev/cfg80211 state.
- Dependencies: cfg80211, firmware event layer, and many later modules depend on these structures for shared state.
- Integration role: acts as the central ABI for internal brcmfmac subsystems.
- Risks/study notes: `iflist` is indexed by `bsscfgidx` while `if2bss` maps firmware `ifidx`; many correctness conditions in `core.c` depend on keeping those arrays synchronized.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/Makefile`
- Purpose: builds the Cypress/Infineon vendor plugin as a separate module object set.
- Important symbols/configuration: adds include paths for local, parent, and shared include directories; outputs `brcmfmac-cyw.o` from `core.o` and `module.o`.
- Dependencies: assumes the surrounding kbuild context supplies `src` and that headers like `<core.h>` and `<fwvid.h>` are reachable through the configured include paths.
- Integration role: packages vendor overrides independently from the base brcmfmac core, consistent with the fwvid registration model.
- Risks/study notes: `obj-m` indicates module-style build in this fragment; how it is integrated into the larger kernel build is outside the visible subset.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/core.c`
- Purpose: Cypress/Infineon vendor override layer for external authentication, extended event mapping, management TX handling, and cfg80211 op customization.
- Important symbols: `brcmf_cyw_ops` exports vendor hooks; `brcmf_cyw_alloc_fweh_info()` sizes the event table to vendor firmware codes; `brcmf_cyw_activate_events()` uses `event_msgs_ext`; `brcmf_cyw_mgmt_tx()` special-cases auth frames through the `"mgmt_frame"` iovar and completion bits on `vif->mgmt_tx_status`; `brcmf_cyw_external_auth()` returns supplicant auth results via `"auth_status"`.
- Dependencies: depends on fwvid vendor hook architecture, cfg80211 mgmt/external-auth APIs, event handling from `fweh.*`, and vendor-private wire structs in `cyw/fwil_types.h`.
- Integration role: adapts generic brcmfmac event codes to vendor-specific firmware numbering and exposes SAE/external-auth behavior expected by newer supplicants.
- Risks/study notes: the auth TX path assumes completion events will arrive and matches them by `packet_id`; timeout/error handling reports status to cfg80211 but keeps vendor semantics fairly opaque. Event parsing trusts minimum structure sizes but otherwise copies frame payloads directly into constructed mgmt frames.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/fwil_types.h`
- Purpose: vendor-specific firmware wire definitions for CYW/Cypress extensions.
- Important symbols: `enum brcmf_event_msgs_ext_command` and `struct brcmf_eventmsgs_ext` define `"event_msgs_ext"` iovar payloads; `struct brcmf_auth_req_status_le` carries external auth request/status state; `struct brcmf_mf_params_le` carries management-frame TX parameters.
- Dependencies: includes the generic `fwil_types.h` and uses wireless constants such as `IEEE80211_MAX_SSID_LEN` and `WLAN_PMKID_LEN`.
- Integration role: shared packing contract between `cyw/core.c` and vendor firmware.
- Risks/study notes: `EVENTMSGS_EXT_STRUCT_SIZE` uses `struct eventmsgs_ext` rather than `struct brcmf_eventmsgs_ext`, which is likely intentional only if another visible type exists elsewhere; from this subset alone it stands out as a naming mismatch to verify.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/module.c`
- Purpose: loadable vendor plugin entry/exit that registers Cypress/Infineon operations with the fwvid subsystem.
- Important symbols: `brcmf_cyw_init()` calls `brcmf_fwvid_register_vendor(BRCMF_FWVENDOR_CYW, ..., &brcmf_cyw_ops)`; exit unregisters it.
- Dependencies: depends on `fwvid.h`, core bus symbols, and `vops.h` for the exported ops table.
- Integration role: enables late-bound vendor behavior without forking the main brcmfmac module.
- Risks/study notes: module import namespace `BRCMFMAC` matches the conditional export pattern in `core.h`; registration order matters if base core probes before plugin load.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/cyw/vops.h`
- Purpose: small declaration wrapper for the Cypress vendor ops table.
- Important symbols: `extern const struct brcmf_fwvid_ops brcmf_cyw_ops;` and convenience macro `CYW_VOPS`.
- Dependencies: consumed by the vendor module and any code selecting vendor ops.
- Integration role: keeps vendor ops declaration centralized and lightweight.
- Risks/study notes: no local include of the `brcmf_fwvid_ops` definition, so include ordering matters.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.c`
- Purpose: debugfs helpers and firmware-memory dump generation.
- Important symbols: `brcmf_debug_create_memdump()` allocates a combined buffer, optionally prepends event/crash payload, pulls RAM contents through bus ops, and publishes via `dev_coredumpv`; `brcmf_debugfs_add_entry()` creates seqfile debugfs entries under the wiphy debugfs dir.
- Dependencies: requires bus hooks `brcmf_bus_get_ramsize()` and `brcmf_bus_get_memdump()`, plus kernel debugfs/devcoredump APIs.
- Integration role: supports crash triage and debugfs visibility used from `core.c` and `feature.c`.
- Risks/study notes: memdump size is entirely driven by bus-reported RAM size; a wrong RAM size from chip setup would inflate allocations or truncate dumps.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.h`
- Purpose: logging/debug API, debug bit definitions, and debug-only helper declarations.
- Important symbols: per-subsystem message bitmasks, `brcmf_err`, `bphy_err`, `brcmf_dbg`, `brcmf_info`, and conditional exports for debugfs/memdump helpers.
- Dependencies: `__brcmf_err()`/`__brcmf_dbg()` implementations live in `common.c`; trace hooks like `trace_brcmf_hexdump` are expected elsewhere.
- Integration role: all visible source files use this header for consistent logging, tracing, and conditional compilation behavior.
- Risks/study notes: `brcmf_info` becomes `brcmf_err` under debug/tracing builds, so message severity is intentionally distorted for visibility.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/dmi.c`
- Purpose: DMI-based board-type selection for devices whose firmware/NVRAM naming cannot be derived reliably from generic DMI strings.
- Important symbols: `struct brcmf_dmi_data`, the sorted `dmi_platform_data[]` quirk table, and `brcmf_dmi_probe()` which first consults the quirk table and otherwise falls back to `sys_vendor-product_name`.
- Dependencies: Linux DMI APIs, Broadcom chip ID constants, and `struct brcmf_mp_device` from `common.h`.
- Integration role: feeds `settings->board_type`, which firmware path construction later uses for board-specific firmware/NVRAM variants.
- Risks/study notes: fallback uses a static global buffer `dmi_board_type`, so it is shared across devices; the file assumes DMI data never changes, which is reasonable for platform firmware identity.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.c`
- Purpose: runtime feature and quirk detection based on firmware capability strings, iovar probing, WLC version thresholds, known firmware IDs, and chip IDs.
- Important symbols: `brcmf_feat_attach()` is the main detector; `brcmf_fwcap_map`, `brcmf_feat_fwfeat_map`, and `brcmf_feat_wlcfeat_map` encode multiple feature-discovery strategies; `brcmf_feat_debugfs_create()` exports feature state and firmware caps.
- Dependencies: firmware communication through `fwil.*`, chip IDs from `brcm_hw_ids.h`, vendor-specific feature attachment via `brcmf_fwvid_feat_attach()`, and module settings from `common.h`.
- Integration role: produces `drvr->feat_flags` and `drvr->chip_quirks`, which later gate monitor format handling, P2P, WOWL behavior, SAE, scan behavior, and workarounds.
- Risks/study notes: feature probing treats any error other than firmware “unsupported” as feature presence in some helpers, because the condition is `err != -BRCMF_FW_UNSUPPORTED`; that is convenient for firmware quirks but broadens false-positive risk if firmware returns unrelated errors.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/feature.h`
- Purpose: canonical internal feature/quirk enumeration and query API.
- Important symbols: `BRCMF_FEAT_LIST` and `BRCMF_QUIRK_LIST` macro tables expand into enums and debug name tables; query helpers are `brcmf_feat_is_enabled()` and `brcmf_feat_is_quirk_enabled()`.
- Dependencies: included widely by code that needs runtime feature checks.
- Integration role: provides a stable index space for feature bits carried in `struct brcmf_pub`.
- Risks/study notes: feature list order is ABI-like within the driver because bit positions derive directly from the macro expansion order.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.c`
- Purpose: asynchronous firmware/NVRAM request pipeline, board-specific filename selection, NVRAM parsing/normalization, and multi-device PCIe NVRAM stripping.
- Important symbols: `struct nvram_parser` and the state-machine helpers normalize NVRAM into NUL-separated `key=value` entries plus a Broadcom length token; `brcmf_fw_nvram_strip()` adds default `boardrev` and optionally overrides `macaddr` from platform MAC; `brcmf_fw_get_firmwares()` drives async requests with board-type fallbacks; `brcmf_fw_alloc_request()` maps chip/revision to concrete paths.
- Dependencies: Linux firmware API, EFI and bcm47xx NVRAM fallbacks, global firmware path from `brcmf_mp_global`, chip naming from `chip.h`, and board-type hints from `common.c`/DMI/ACPI/OF.
- Integration role: sits between chip detection and bus-specific firmware boot, packaging all needed artifacts into `struct brcmf_fw_request`.
- Risks/study notes: NVRAM stripping has two PCIe multi-device formats and silently returns no NVRAM if matching fails; parser accepts broad printable ASCII and strips comments/blank lines but will truncate on `BRCMF_FW_MAX_NVRAM_SIZE`. Async callbacks free the whole request on failure, so ownership is subtle.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/firmware.h`
- Purpose: firmware mapping/request data structures and helper macros.
- Important symbols: `struct brcmf_firmware_mapping`, `struct brcmf_fw_item`, `struct brcmf_fw_request`, `struct brcmf_fw_name`; macros `BRCMF_FW_DEF`, `BRCMF_FW_CLM_DEF`, and `BRCMF_FW_ENTRY` build firmware tables and `MODULE_FIRMWARE` declarations.
- Dependencies: consumed by bus implementations and `firmware.c`.
- Integration role: standardizes how chip-specific firmware tables are described and how request bundles are handed to the async loader.
- Risks/study notes: `board_types` allows multiple fallback names; request consumers must understand ownership of binary firmware vs allocated NVRAM blobs.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.c`
- Purpose: transmit flowring management for msgbuf-style transports, including hash-based flow lookup/creation, queueing, flow-control backpressure, and TDLS peer handling.
- Important symbols: `brcmf_flowring_lookup()/create()` hash flows by destination/fifo/ifidx, with special multicast and station-vs-AP modes; `brcmf_flowring_enqueue()/dequeue()` implement high/low watermark blocking; `brcmf_flowring_configure_addr_mode()` and TDLS helpers adjust routing semantics.
- Dependencies: relies on `struct brcmf_flowring` from `flowring.h`, `msgbuf.h` for remote deletion, interface lookup from `core.c`, and netdevice skb queues.
- Integration role: decouples transport TX scheduling from per-peer/per-priority queue management and signals netif queue stop/wake through `brcmf_txflowblock_if()`.
- Risks/study notes: hash table uses linear probing with no explicit tombstone state beyond zero MAC plus invalid ifidx; flow creation returns `-ENOMEM` in a `u32`, while failure sentinel is also a `u32` constant, so callers must interpret carefully. Watermark logic is intentionally lock-light and compensates with a recheck for races.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.h`
- Purpose: flowring data structures and API.
- Important symbols: `struct brcmf_flowring_hash`, `struct brcmf_flowring_ring`, `struct brcmf_flowring_tdls_entry`, and `struct brcmf_flowring`.
- Dependencies: depends on `BRCMF_MAX_IFS` from `core.h` and `enum proto_addr_mode` from protocol-layer headers.
- Integration role: shared contract for bus/protocol code that schedules firmware flowrings.
- Risks/study notes: `BRCMF_FLOWRING_HASHSIZE` is fixed at 512 and must remain a power of two for the masking logic used in `flowring.c`.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.c`
- Purpose: firmware event queueing, mapping, worker-based dispatch, interface-event special handling, and event-mask activation.
- Important symbols: `struct brcmf_fweh_queue_item` stores copied event packets for deferred processing; `brcmf_fweh_attach()/detach()` allocate per-driver event state; `brcmf_fweh_register()/unregister()` manage handlers; `brcmf_fweh_process_event()` validates and enqueues raw firmware events; `brcmf_fweh_activate_events()` builds and pushes the mask.
- Dependencies: cfg80211, protocol layer, bus layer, vendor fwvid hooks for event-code remapping and activation overrides, and `core.c` interface management.
- Integration role: central asynchronous event dispatcher between firmware transport RX paths and higher-level state machines.
- Risks/study notes: IF events are treated specially and may create/remove interfaces before ordinary handler dispatch. Handler lookup is done on firmware event indices after optional mapping, so vendor-provided `num_event_codes` and mapping tables must be consistent.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fweh.h`
- Purpose: firmware event ABI definitions, public event-handling API, and event packet validation helpers.
- Important symbols: `enum brcmf_fweh_event_code` spans native and abstracted event codes; `struct brcmf_event`, `struct brcmf_event_msg_be`, and `struct brcmf_event_msg` define wire and host formats; `struct brcmf_fweh_info` stores handlers, masks, mapping, and queue state.
- Dependencies: Linux skbuff and Ethernet headers; higher layers use these enums for registration and event interpretation.
- Integration role: formal contract between RX/protocol code, vendor event mapping, and event consumers.
- Risks/study notes: abstract event codes set `BIT(31)` to avoid collisions with firmware-native numbers; any vendor mapping table must preserve that assumption.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.c`
- Purpose: firmware interface layer for issuing ioctl/dcmd/iovar/bsscfg/xtlv operations with protocol serialization and uniform error handling.
- Important symbols: `brcmf_fil_cmd_data()` is the common engine over `brcmf_proto_set_dcmd/query_dcmd`; higher-level wrappers include `brcmf_fil_iovar_data_set/get()`, `brcmf_fil_bsscfg_data_set/get()`, and `brcmf_fil_xtlv_data_set/get()`. Buffer construction helpers are `brcmf_create_iovar()`, `brcmf_create_bsscfg()`, and `brcmf_create_xtlv()`.
- Dependencies: transport protocol hooks in `proto.h`, debug tracing, XTLV packing helpers, and shared `drvr->proto_buf` plus `proto_block` mutex from `core.h`.
- Integration role: nearly every visible subsystem uses this file to talk to firmware; it is the uniform marshaling and synchronization layer above raw protocol transport.
- Risks/study notes: all requests share a single `proto_buf` protected by `proto_block`, so callers must not expect parallel firmware transactions. If `ifp->fwil_fwerr` is set, raw firmware error codes are returned instead of Linux errno translation, which changes semantics for feature probing.

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmfmac/fwil.h`
- Purpose: firmware command constants and inline typed wrappers over the FWIL data APIs.
- Important symbols: command IDs such as `BRCMF_C_GET_REVINFO`, `BRCMF_C_SET_MONITOR`, `BRCMF_C_GET_VAR`, and `BRCMF_C_SET_VAR`; typed inline helpers for integer set/get/query across cmd, iovar, bsscfg, and xtlv operations.
- Dependencies: requires `struct brcmf_if` and the FWIL implementations in `fwil.c`.
- Integration role: gives the rest of brcmfmac a concise, endian-safe way to issue firmware commands without duplicating buffer marshalling.
- Risks/study notes: command numbers are firmware ABI, not self-describing enums; misuse of the typed wrappers can still happen if caller-provided buffer sizes or expected endianness do not match firmware payload formats.
