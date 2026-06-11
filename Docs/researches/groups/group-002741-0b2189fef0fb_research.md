## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.h`
- Purpose: public MAC-layer header for ath12k; defines driver/mac80211 interface surface, policy constants, capability helpers, and the large set of `ath12k_mac_*` entry points used across scan, vdev, station, channel, MLO, and regulatory flows.
- Important symbols/config: keepalive overrides (`ATH12K_KEEPALIVE_*`), peer kickout threshold, link ID constants (`ATH12K_DEFAULT_LINK_ID`, `ATH12K_FIRST_SCAN_LINK`), bandwidth/GI/LTF enums, `ath12k_reg_tpc_power_info`, HE capability bit extractors, and the `ath12k_mac_op_*` prototypes that map almost 1:1 to `mac80211` callbacks.
- Dependencies/integration/risk notes: depends on `mac80211`, `cfg80211`, and `wmi.h`; this is effectively the ABI between ath12k core/mac files and the rest of the driver. Header changes are high blast-radius, especially around MLO link accounting, rate/bandwidth conversion, and regulatory/TPC helpers; study it as the index of what `mac.c` must implement and what other subsystems call.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.c`
- Purpose: implements ath12k’s MHI controller lifecycle for PCI devices: register/unregister, power transitions, suspend/resume, crash/RDDM handling, and low-level vector/register reset helpers.
- Important symbols/config: `MHI_TIMEOUT_DEFAULT_MS`, OTP board-ID selection for dual-MAC firmware, callback translation helpers, `ath12k_mhi_register()`, `ath12k_mhi_start()/stop()`, and the internal state machine driven by `enum ath12k_mhi_state` plus bitfield helpers `ath12k_mhi_set_state_bit()` / `ath12k_mhi_check_state_bit()`.
- Dependencies/integration/risk notes: depends on PCI register accessors from `pci.c`, MHI core APIs (`mhi_register_controller`, `mhi_sync_power_up`, `mhi_force_rddm_mode`), and ath12k reset work queues. Main risks are state-machine misuse, consecutive crash/RDDM events, MSI/vector allocation assumptions, and suspend/resume ordering; the QRTR comment in `ATH12K_MHI_POWER_ON` is important because MHI mission mode must exist before IPC resume consumers run.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.h`
- Purpose: small header exposing MHI register offsets, the ath12k-specific MHI state enum, and the exported MHI control functions.
- Important symbols/config: PCIe vector DB/status register offsets, `MHISTATUS`/`MHICTRL`, `MHICTRL_RESET_MASK`, and `enum ath12k_mhi_state`.
- Dependencies/integration/risk notes: included by PCI-side code; values here are hardware-facing and effectively part of the device programming contract. Note that `ATH12K_MHI_RDDM` exists in the enum but is not handled in `mhi.c`, so readers should treat it as reserved/unused unless another file consumes it.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.c`
- Purpose: builds and updates P2P Notice of Absence information elements stored on AP/P2P vifs, using firmware-provided WMI NOA data.
- Important symbols/config: `ath12k_p2p_noa_ie_fill()`, `_len_compute()`, `_assign()`, `__ath12k_p2p_noa_update()`, and `ath12k_p2p_noa_update_by_vdev_id()`; the code formats a vendor IE plus `ieee80211_p2p_noa_attr`/descriptor array.
- Dependencies/integration/risk notes: depends on `mac80211`, `core.h`, `mac.h`, `p2p.h`, and WMI bitfield helpers/types. Concurrency is explicit: `ar->data_lock` protects `ahvif->u.ap.noa_data/noa_len`, RCU is used while iterating active interfaces, and allocations use `GFP_ATOMIC`; risks are stale `deflink` assumptions for MLO-capable vif structures, descriptor count trust from firmware, and lost updates on allocation failure.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/p2p.h`
- Purpose: header for the minimal P2P NOA update API.
- Important symbols/config: `struct ath12k_p2p_noa_arg` bundles `(vdev_id, ar, noa)` for interface iteration; exports `ath12k_p2p_noa_update()` and `_by_vdev_id()`.
- Dependencies/integration/risk notes: depends on `wmi.h` and forward declarations from broader ath12k headers. This file is intentionally narrow; the notable study point is that P2P state propagation is keyed by firmware `vdev_id`, not by mac80211 vif pointer alone.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.c`
- Purpose: primary PCI transport implementation for ath12k: BAR claiming, register windowing, MSI/IRQ setup, CE/DP interrupt handling, reset/power sequencing, MHI bring-up/teardown, coredump download, PM hooks, and PCI driver registration.
- Important symbols/config: windowing macros and `ath12k_pci_read32()/write32()`, MSI layouts (`msi_config_one_msi`, `irq_name[]`), reset helpers (`ath12k_pci_sw_reset`, `ath12k_pci_soc_global_reset`), IRQ paths for CE and DP/NAPI, `ath12k_pci_power_up()/power_down()`, and probe/remove/shutdown/PM entry points.
- Dependencies/integration/risk notes: tightly coupled to `core`, `hal`, `ce`, `mhi`, QMI CE config, PCI subsystem, and NAPI; it is the hub that wires transport to higher layers through `ath12k_hif_ops`. Key risks are register-window correctness, ASPM/MSI corner cases, wake/release around accesses past `ACCESS_ALWAYS_OFF`, error-unwind complexity in probe, and lifetime ordering across reset, MHI, IRQs, and workqueues; the coredump path also assumes MHI image metadata is populated.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.h`
- Purpose: PCI transport definitions for register offsets, MSI/user-vector structures, transport ops, per-device PCI state, and exported PCI/HIF helpers.
- Important symbols/config: reset and wake register constants, QRTR node-ID helpers, PCI window-region bounds, `struct ath12k_msi_config`, `enum ath12k_pci_flags`, `struct ath12k_pci`, and `struct ath12k_pci_driver`.
- Dependencies/integration/risk notes: depends on Linux PCI/MHI plus `core.h`; this header defines most of the shared transport state consumed by `pci.c`, `mhi.c`, and family-specific PCI drivers. Study `struct ath12k_pci` carefully because fields like `mhi_state`, `register_window`, `flags`, `qmi_instance`, and `window_reg_addr` drive many cross-file behaviors.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.c`
- Purpose: manages peer creation/deletion and link-station lookup state, including MLO link-peer deletion coordination and an address-indexed rhashtable for `ath12k_link_sta`.
- Important symbols/config: wait helpers around DP peer mapping, `ath12k_peer_create()`, `ath12k_peer_delete()`, `ath12k_peer_mlo_link_peers_delete()`, `ath12k_peer_ml_alloc()`, and the `ath12k_link_sta_rhash_*` table lifecycle/helpers.
- Dependencies/integration/risk notes: depends on DP peer APIs, WMI peer create/delete commands, mac80211 station/vif objects, wiphy locking, completions, and MLO link metadata. Main risks are racey sequencing between WMI responses and DP map/unmap events, manual `ar->num_peers` accounting, partial failure during multi-link delete, and assumptions that created peers become visible in DP before cleanup fallback runs.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/peer.h`
- Purpose: exposes peer lifecycle and link-station hash helpers to the rest of ath12k.
- Important symbols/config: exported peer CRUD functions, MLO link-peer delete helper, ML peer-ID allocator, and link-station rhashtable helpers.
- Dependencies/integration/risk notes: depends on `dp_peer.h`; this header shows the public ownership split: DP owns low-level peer map/unassign functions, while this file owns WMI-driven peer lifecycle and station-address indexing.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.c`
- Purpose: implements the Qualcomm QMI control plane used during firmware bring-up: capability exchange, indication registration, target memory allocation/assignment, BDF/regdb/calibration download, M3/AUX ucode delivery, firmware mode/config/ini sequencing, and async event processing from the QRTR service.
- Important symbols/config: large `qmi_elem_info` tables define message schemas; runtime logic centers on `ath12k_qmi_host_cap_send()`, `_phy_cap_send()`, `_respond_fw_mem_request()`, `_request_target_cap()`, `_load_bdf_qmi()`, `_wlanfw_m3_info_send()`, `_wlanfw_aux_uc_info_send()`, `_wlanfw_wlan_cfg_send()`, `_wlanfw_mode_send()`, and `ath12k_qmi_driver_event_work()`. MLO-specific host-cap assembly and shared-memory handling are notable.
- Dependencies/integration/risk notes: depends on Linux QMI/QRTR, firmware loading, DMA APIs, reserved memory/DT, ACPI/SMBIOS hooks, and ath12k hw-group/MLO state. Risks are high: event ordering across server-arrive/mem-ready/fw-ready, large memory allocation fallback (`target_mem_delayed`), shared MLO chunk lifetime across devices, mixed fixed-memory vs coherent-DMA paths, and many protocol fields whose correctness is schema-sensitive; study the event-worker switch as the control-plane state machine.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/qmi.h`
- Purpose: QMI protocol/header surface for ath12k, containing constants, enums, runtime state structs, protocol message structs, and small event-block helpers.
- Important symbols/config: service IDs/version/instance IDs, BDF/calibration constants, `enum ath12k_qmi_event_type`, `struct ath12k_qmi`, memory-region structs, host-cap/MLO-related structs, request/response structs for mem, cap, BDF, M3, AUX_UC, WLAN mode/config/ini, and `enum ath12k_qmi_target_mem`.
- Dependencies/integration/risk notes: depends on `linux/soc/qcom/qmi.h`; this file is both internal driver API and protocol schema declaration. It is effectively ABI-like with firmware, so field ordering, sizes, max lengths, and message IDs are the main study targets; duplicated-looking constants and placeholder structs reflect protocol framing rather than ordinary C modeling.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.c`
- Purpose: handles regulatory-domain processing and synchronization between firmware, mac80211/cfg80211, and per-radio channel lists, including user country changes, regdomain construction from firmware rules, and deferred channel-list updates.
- Important symbols/config: default world regdomain, `ath12k_reg_notifier()`, `ath12k_reg_update_chan_list()`, `ath12k_regd_update()`, `ath12k_reg_build_regd()`, ETSI weather-radar band splitting, rule/flag mapping helpers, validation/reset helpers, and the two workqueue handlers for regdomain application and channel-list pushes.
- Dependencies/integration/risk notes: depends on `cfg80211` regulatory core, WMI regulatory/channel commands, mac state (`scan`, `11d`), and ath12k frequency-range tracking. Risks are subtle: per-radio vs shared-wiphy synchronization, choosing 6 GHz pdev rules preferentially, blocking on scan/11d completions before sending channel lists, fallback behavior on firmware/host mismatch, and correct translation of firmware flags to nl80211 rules, especially DFS/PSD/320 MHz behavior.

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/reg.h`
- Purpose: header for ath12k regulatory support types and entry points.
- Important symbols/config: timeout and frequency bounds, DFS-region/status enums, `struct ath12k_reg_rule`, `struct ath12k_reg_info` with full 2G/5G/6G rule storage, PHY bitmap flags for disabling HE/EHT, and exported functions for regdomain build/update/validation and work handlers.
- Dependencies/integration/risk notes: depends on Linux regulatory headers and WMI enums referenced through included ath12k headers. The main study value is the shape of `ath12k_reg_info`: it mirrors firmware regulatory payloads, including per-AP/client 6 GHz variants, so memory ownership and reset semantics in `reg.c` follow directly from this schema.
