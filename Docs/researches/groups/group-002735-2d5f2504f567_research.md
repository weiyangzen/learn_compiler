## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.h`
- Purpose: public MAC-layer header for ath11k; centralizes capability bit definitions, scan/11d constants, bandwidth/NSS helpers, and function declarations used across the driver.
- Important symbols: `ATH11K_KICKOUT_THRESHOLD`; keepalive constants deliberately set high so hostapd owns behavior; HT/VHT capability bitfields such as `WMI_HT_CAP_*`, `WMI_VHT_CAP_*`; OBSS-PD threshold flags; `ATH11K_SCAN_11D_INTERVAL`.
- Dependencies: `mac80211`, `cfg80211`, and local `wmi.h`; almost every prototype bridges ath11k internals to cfg80211/mac80211 or firmware WMI encodings.
- Integration role: declares the MAC registration lifecycle (`allocate/register/unregister/destroy`), vif/pdev lookup helpers, scan completion hooks, TX/RX rate conversion helpers, beacon handling, keepalive programming, and firmware stats/TPC fill routines.
- Risks/study notes: this file is effectively ABI glue inside the driver; many bit definitions must exactly match firmware expectations. The capability defaults (`WMI_*_DEFAULT_ALL`) and bandwidth/RU/GI translation helpers are good entry points for understanding host/firmware feature negotiation.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.c`
- Purpose: implements MHI controller setup and lifecycle for PCI ath11k devices, including hardware-specific channel/event-ring layouts, power transitions, and crash callback handling.
- Important symbols/config: per-chip configs `ath11k_mhi_config_qca6390` and `ath11k_mhi_config_qcn9074`; `RDDM_DUMP_SIZE`; `MHI_TIMEOUT_DEFAULT_MS`; status callback cache `mhi_pre_cb` prevents repeated RDDM-triggered reset queuing.
- Dependencies: Linux MHI core, PCI/MSI helpers, DT reserved-memory parsing, ath11k PCI register access (`ath11k_pcic_read32/write32`), core firmware-path helpers, and ath11k workqueues/reset flow.
- Integration role: `ath11k_mhi_register()` allocates/configures the controller, chooses firmware source and chip config, wires runtime/status/register callbacks, and registers with the MHI bus; `start/stop/suspend/resume/coredump` drive firmware transport state transitions used by `pci.c`.
- Risks/study notes: MSI vector ownership depends on `ATH11K_FLAG_MULTI_MSI_VECTORS`; fixed-memory platforms derive IOVA from DT `memory` nodes; crash handling is asynchronous and gated by unregister state. The reset-vector clear helpers and `MHICTRL_RESET_MASK` sequencing matter for recovery correctness.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.h`
- Purpose: small MHI interface header exposing ath11k MHI lifecycle APIs and the PCI/MHI register offsets used during reset/vector clearing.
- Important symbols: `PCIE_TXVECDB`, `PCIE_TXVECSTATUS`, `PCIE_RXVECDB`, `PCIE_RXVECSTATUS`, `MHISTATUS`, `MHICTRL`, `MHICTRL_RESET_MASK`.
- Dependencies: includes `pci.h` so callers can pass `struct ath11k_pci` / `struct ath11k_base`.
- Integration role: consumed mainly by PCI bring-up/reset code; `ath11k_mhi_clear_vector()` and `ath11k_mhi_set_mhictrl_reset()` are part of the low-level reset path in `pci.c`.
- Risks/study notes: register constants here are hardware-facing and must stay aligned with the SoC PCIe/MHI block; mismatches would break reset and recovery before higher layers initialize.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.c`
- Purpose: builds and installs P2P Notice of Absence vendor IE data from firmware-provided `ath11k_wmi_p2p_noa_info`.
- Important symbols: `ath11k_p2p_noa_ie_fill()` serializes the Wi-Fi Alliance P2P IE; `ath11k_p2p_noa_ie_len_compute()` suppresses empty NOA/OPPPS state; `ath11k_p2p_noa_update_by_vdev_id()` finds the right vif via `ieee80211_iterate_active_interfaces_atomic`.
- Dependencies: `wmi.h` bitfield definitions, `mac.h`/core vif types, mac80211 P2P structures (`struct ieee80211_p2p_noa_attr`), spinlock-protected `ar->data_lock`.
- Integration role: firmware NOA updates are translated into cached per-vif beacon/probe-response IE payload (`arvif->u.ap.noa_data` / `noa_len`) for AP/P2P GO operation.
- Risks/study notes: memory ownership is explicit and lock-protected; updates free/replace cached IE atomically under `data_lock`. The code only touches the targeted `vdev_id`, so cross-vif leakage is avoided if IDs are correct.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/p2p.h`
- Purpose: declares the P2P NOA update interface and the tiny iterator argument struct used for vdev-targeted updates.
- Important symbols: `struct ath11k_p2p_noa_arg`, `ath11k_p2p_noa_update()`, `ath11k_p2p_noa_update_by_vdev_id()`.
- Dependencies: local `wmi.h` plus forward use of ath11k vif/core types from included headers elsewhere.
- Integration role: header boundary between firmware event handling and P2P IE caching logic in `p2p.c`.
- Risks/study notes: very thin API; correctness depends on callers supplying a valid `ath11k_wmi_p2p_noa_info` lifetime during update.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.c`
- Purpose: main PCI transport driver for ath11k devices; owns probe/remove, BAR mapping, MSI allocation, power/reset sequencing, MHI startup, IRQ configuration, suspend/resume, and optional firmware coredump packaging.
- Important symbols/config: supported PCI IDs (`QCA6390`, `QCN9074`, `WCN6855`); DMA masks; device-specific `ath11k_pci_ops_*`; one-vector fallback `msi_config_one_msi`; reset helpers like `ath11k_pci_sw_reset()` and ASPM handling flags.
- Dependencies: Linux PCI/MSI/PM APIs, ath11k core/HIF/MHI/PCIC/QMI/HAL/CE, device-tree `memory-region` detection, workqueues, and devcoredump support when enabled.
- Integration role: `ath11k_pci_probe()` wires the whole stack in order: claim device, identify hw revision, init MSI config, pre-init core, register MHI, init SRNG/CE/IRQ, then `ath11k_core_init()` and optional cold-boot firmware reset. HIF ops exported here are the transport backend used by core code.
- Risks/study notes: initialization and teardown are highly ordered and error-path heavy. Single-MSI fallback materially changes behavior: shared/non-balancing IRQs, ASPM kept disabled, and transport wake behavior differs. The coredump path concatenates MHI paging/RDDM plus QMI memory segments into an ath11k-specific TLV file format.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.h`
- Purpose: defines PCI-reset/register constants and the `struct ath11k_pci` private state carried in `ab->drv_priv`.
- Important symbols: reset and power-control register offsets, L1SS/QSERDES tuning macros, `ATH11K_PCI_ASPM_RESTORE`, and fields like `mhi_ctrl`, `mhi_pre_cb`, `register_window`, `window_lock`, `dma_mask`.
- Dependencies: Linux MHI plus `core.h`; register macros rely on `ab->hw_params.regs`.
- Integration role: shared state for `pci.c`, `mhi.c`, and windowed PCI register access in `pcic.c`.
- Risks/study notes: `register_window` caching is concurrency-sensitive and protected by `window_lock`; wrong hw-param register tables would corrupt low-level reset/link tuning.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.c`
- Purpose: common PCIe transport plumbing below `pci.c`: MSI user assignment, windowed MMIO access, CE/DP IRQ setup, NAPI/tasklet interrupt servicing, and service-to-CE mapping.
- Important symbols/config: static `ath11k_msi_config[]` per hardware revision; IRQ name table; `ATH11K_FLAG_MULTI_MSI_VECTORS` gates many behaviors; exported accessors `ath11k_pcic_read32/write32/read`.
- Dependencies: ath11k core/CE/DP/debug infrastructure, Linux IRQ/NAPI/tasklet APIs, and the PCI ops registered by `pci.c`.
- Integration role: gives the HIF layer consistent read/write and IRQ-management primitives. `ath11k_pcic_config_irq()` sets CE interrupts first, then DP/ext groups; `ath11k_pcic_start()` marks device init complete and posts CE RX buffers.
- Risks/study notes: wakeup-on-register-access is conditional on `ATH11K_FLAG_DEVICE_INIT_DONE` and high offsets; failed wake still allows reads for crash diagnostics. IRQ enable/disable paths differ sharply between multi-vector and single-vector modes, so debugging interrupt issues requires tracking that flag first.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pcic.h`
- Purpose: public declarations/constants for the common PCIe transport layer.
- Important symbols: IRQ index offsets (`ATH11K_PCI_IRQ_CE0_OFFSET`, `ATH11K_PCI_IRQ_DP_OFFSET`), wake CE index, PCI window register layout, `ATH11K_PCI_ACCESS_ALWAYS_OFF`.
- Dependencies: `core.h`.
- Integration role: consumed by PCI, MHI, and other transport-aware code to do register access, MSI lookup, IRQ management, and CE wake-special-case handling.
- Risks/study notes: constants here define the internal numbering scheme used across IRQ tables and MMIO window selection; incorrect updates would desynchronize several source files.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.c`
- Purpose: manages peer object lifetime and lookup across firmware map/unmap events, WMI peer create/delete commands, and fast lookup tables.
- Important symbols: list-based find helpers plus rhashtable-backed `ath11k_peer_find_by_addr()` / `find_by_id()`; create/delete wait paths use `peer_mapping_wq` and `peer_delete_done`; `ath11k_peer_rhash_add/delete` maintain dual indexes.
- Dependencies: ath11k core locks (`base_lock`, `tbl_mtx_lock`, `conf_mutex`), WMI peer commands, Linux rhashtable, wait queues/completions, and `ath11k_sta` metadata setup.
- Integration role: firmware HTT/WMI peer mapping events create/remove backing `struct ath11k_peer`; higher MAC logic uses these objects for station state, security type, RX TIDs, and TCL metadata peer-id tagging.
- Risks/study notes: concurrency is the main topic here. List and hash tables are updated under both `base_lock` and `tbl_mtx_lock`; create/delete has a band-transition special case where the same MAC may exist briefly on another `vdev_id`. Fallback delete during failed create is important for consistency.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/peer.h`
- Purpose: defines `struct ath11k_peer` and declares peer-management APIs.
- Important symbols: peer identity (`vdev_id`, `addr`, `peer_id`, `ast_hash`, `hw_peer_id`, `pdev_idx`), per-peer security state, RX TIDs, key slots, and the two `rhash_head` members for ID/address indexing.
- Dependencies: relies on types from mac80211, DP, WMI, and ath11k core headers included elsewhere.
- Integration role: shared data model for peer management, data path security, and station association state.
- Risks/study notes: comment says `keys[]` are protected by `ab->data_lock`; callers need to respect that separation from the base/table locks used for lifetime management.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.c`
- Purpose: implements the QMI control plane used to negotiate firmware capabilities, memory layout, board/calibration data download, M3 firmware handoff, WLAN mode/config requests, and asynchronous firmware lifecycle events.
- Important symbols/config: large `qmi_elem_info` tables define the on-wire schema for host capability, indication registration, memory request/response, device info, target capability, BDF download, M3 info, WLAN mode/config/ini, and readiness indications; global module param `ath11k_cold_boot_cal`; platform capability bits like `PLATFORM_CAP_PCIE_GLOBAL_RESET`.
- Dependencies: Linux QMI/QRTR stack, firmware loader, DT reserved memory/ioremap, DMA allocation, ath11k core/HIF/debug, and workqueues. It also interacts with MHI-backed firmware bundles via `ab->fw.*`.
- Integration role: `ath11k_qmi_init_service()` creates the QMI handle, lookup, and ordered event workqueue; callbacks translate QMI indications into internal events; `ath11k_qmi_driver_event_work()` sequences higher-level actions such as host-cap send, memory response, BDF download, M3 info send, cold-boot calibration, and final `ath11k_core_qmi_firmware_ready()`.
- Risks/study notes: this is the main firmware boot/recovery state machine. Key subtleties are delayed memory allocation fallback for large contiguous requests, fixed-memory-region vs DMA-allocation paths, hybrid-bus BAR remap via device-info QMI, and the split between FW_READY and FW_INIT_DONE handling. Read this together with `qmi.h` and `pci.c` to understand bring-up ordering.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/qmi.h`
- Purpose: QMI protocol/header definitions for ath11k, including message IDs, size limits, enums, request/response structs, driver-side state, and public service-control APIs.
- Important symbols: service IDs/instance IDs, timeouts, memory region types, BDF types, event enum `ath11k_qmi_event_type`, `struct ath11k_qmi` state container, and all QMI request/response C structs mirrored by `qmi.c` element-info tables.
- Dependencies: Linux QMI core, mutex/spinlock/workqueue primitives, and CE/core data structures.
- Integration role: this is the internal protocol contract between ath11k and Qualcomm firmware; `qmi.c` serializes/deserializes exactly these layouts.
- Risks/study notes: header values are effectively wire ABI. The fixed array limits (`MAX_NUM_MEM_SEG`, `MAX_NUM_CE`, `MAX_DATA_SIZE`) constrain what `qmi.c` can encode. `ATH11K_HOST_VERSION_STRING` is currently `"WIN"`, which is notable because it is sent in WLAN config.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.c`
- Purpose: regulatory-domain management for ath11k: receives firmware regulatory channel lists, builds cfg80211 regdomains, handles user country changes, updates firmware scan channel lists, and manages 6 GHz / ETSI weather-radar specifics.
- Important symbols/config: fallback `ath11k_world_regd`; `ath11k_reg_notifier()` for self-managed wiphy requests; `ath11k_reg_build_regd()` constructs rules from firmware `cur_regulatory_info`; `ath11k_regd_intersect()` enforces intersection with default regd on user changes; weather radar CAC handling around `5590-5650 MHz`.
- Dependencies: cfg80211/regulatory core, WMI country/channel-list commands, ath11k MAC 11d scan state, workqueues, and per-radio stored regdomain state in `ath11k_base`.
- Integration role: keeps driver, firmware, and userspace regulatory state aligned. `ath11k_reg_handle_chan_list()` stores default/new regdomains, triggers `regd_update_work`, and `ath11k_reg_update_chan_list()` sends active channel lists back to firmware.
- Risks/study notes: explicit comment says same-phy multi-interface concurrency is not yet represented in regdomain selection; first vif type is used as a proxy. Fallback/revert behavior on regd-update failure is still TODO, so error paths can leave host and firmware temporarily divergent.

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/reg.h`
- Purpose: regulatory public header with DFS-region enum, PHY capability flags, and exported helpers.
- Important symbols: `enum ath11k_dfs_region`, `ATH11K_REG_PHY_BITMAP_NO11AX`, and APIs such as `ath11k_reg_build_regd()`, `ath11k_reg_handle_chan_list()`, `ath11k_reg_set_cc()`.
- Dependencies: Linux regulatory headers plus forward declarations for ath11k base/radio structures.
- Integration role: interface between WMI/event handling, MAC registration, and regulatory update work.
- Risks/study notes: header is thin; the key conceptual split is between building/storing regdomains and pushing active channel lists/country codes back to firmware.
