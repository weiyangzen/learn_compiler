## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/main.c`
Implements the MEI-side SAP transport and lifecycle for `iwlwifi`: shared DMA memory setup, SAP/ME handshakes, ownership arbitration, packet ring movement, cached state replay, debugfs, and exported APIs like `iwl_mei_get_nvm()`, `iwl_mei_get_ownership()`, and `iwl_mei_host_associated()`. Core state lives in singleton globals plus `struct iwl_mei`/`struct iwl_mei_cache`; synchronization mixes `iwl_mei_mutex`, `data_q_lock`, RCU, waitqueues, and workqueues (`send_csa_msg_wk`, `netdev_work`, `ownership_dwork`), and the file depends heavily on MEI client APIs, netdev RX handlers, and SAP layouts from `sap.h`.

Integration-wise this is the bridge between host `iwlwifi` and CSME firmware: it bootstraps SAP, mirrors host config into cached notifications, routes RX/TX packets through shared rings, and reacts to CSME control messages such as AMT state, filters, ownership transfer, PLDR, and NVM delivery. Risks/study notes: the singleton design forbids multiple instances; teardown ordering is subtle and explicitly tries to avoid ABBA, stale netdev pointers, and MEI RX races; and `iwl_mei_send_sap_msg_payload()` appears to call `iwl_mei_write_cyclic_buf()` with `q_head` in the `cldev` slot, which is a notable type/bug smell worth verifying against the real tree.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/net.c`
Provides SAP RX/TX packet filtering and copying logic for frames shared with CSME, centered on `iwl_mei_rx_filter()` for inbound traffic and `iwl_mei_tx_copy_to_csme()` for DHCP egress mirroring. It parses Ethernet, ARP, IPv4, TCP/UDP, ICMP, and partial ICMPv6 metadata using `struct iwl_sap_oob_filters` from `sap.h`, skb header helpers, and `iwl_mei_add_data_to_ring()` from `main.c`.

Its integration role is policy enforcement for “which packets should also reach CSME”, with host-pass vs consume decisions mapped to Linux `rx_handler_result_t`. Risks/study notes: IPv6 filtering is effectively unimplemented (`TODO` stub), malformed/truncated packets usually fall back to host handling, and DHCP copying rebuilds an Ethernet header from 802.11 metadata, so header assumptions and headroom correctness matter.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/sap.h`
Defines the SAP wire protocol and shared ABI between host driver and CSME WLAN firmware: MEI message IDs, SAP message IDs, packed headers, ownership/control messages, NVM payloads, connection state structs, filters, and PLDR payloads. The comments are unusually important here because they describe handshake order, ownership semantics, and how shared memory queues complement low-bandwidth MEI signaling.

This header is the contract consumed by `mei/main.c`, `mei/net.c`, and tracing headers, and it also aliases some MEI auth/cipher enums from `mei/iwl-mei.h`. Risks/study notes: all structs are `__packed` ABI objects, several fields/comments remain `TODO` or deprecated, and version drift is a real concern because queue sizes and notification meanings are versioned elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace-data.h`
Defines the data-plane tracepoint `trace_iwlmei_sap_data()` when `CONFIG_IWLWIFI_DEVICE_TRACING` is enabled, plus `enum iwl_sap_data_trace_type` and `iwlmei_sap_data_offset()` to strip protocol headers before recording payloads. It depends on `sap.h`, skb helpers, and kernel tracepoint infrastructure.

Its role is observability for RX-to-air, TX-from-air, dropped RX, and DHCP mirror flows without affecting production builds when tracing is off. Study note: the offset logic intentionally differs by trace type, so any SAP header layout change must stay synchronized with this helper.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace.c`
Minimal tracepoint instantiation unit: sets `CREATE_TRACE_POINTS` and includes `trace.h` and `trace-data.h` outside sparse checker builds. It has no runtime logic beyond providing tracepoint definitions to the module.

Integration-wise it is required so the trace macros used in `main.c` and `net.c` resolve to real tracepoints when tracing is enabled. Low risk, but build/link failures here would break all SAP tracing.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/trace.h`
Defines control-plane tracepoints `trace_iwlmei_sap_cmd()` and `trace_iwlmei_me_msg()` behind `CONFIG_IWLWIFI_DEVICE_TRACING`, capturing SAP command bodies and ME message metadata. It depends on `sap.h` and tracepoint macros, and records decoded type/len/seq fields for easier debug.

This is the companion to `trace-data.h`: together they expose both SAP shared-memory commands and MEI transport events. Study note: `iwlmei_me_msg` stores `type` as `u8` even though the source field is `__le32`, which is fine for current enum values but narrows the ABI representation.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/Makefile`
Build manifest for the `iwlmld` object set, gated by `CONFIG_IWLMLD`, with optional `debugfs.o`, `led.o`, `d3.o`, and `tests/` subdir depending on kernel config. `subdir-ccflags-y += -I$(src)/../` exposes parent include paths across the MLD submodule.

Its role is purely integration/build wiring, but it also shows the rough subsystem decomposition: scan, tx/rx, BA, AP, power, MLO, time sync, FTM, NAN, etc. Study note: any new MLD compilation unit must be added here or it remains dead code.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.c`
Implements RX BA session management and per-queue reorder buffering for AMPDU traffic: frame release notifications, BAR handling, BA add/remove, in-order release, and timer-based session expiry. Key symbols are `iwl_mld_reorder()`, `iwl_mld_ampdu_rx_start()`, `iwl_mld_ampdu_rx_stop()`, and the firmware command helpers for `RX_BAID_ALLOCATION_CONFIG_CMD`.

This code integrates firmware BAIDs with mac80211 station/TID state using RCU-protected `mld->fw_id_to_ba[]`, per-queue skb lists, and queue sync on DELBA. Risks/study notes: AMSDU handling is carefully special-cased to avoid premature release, timer expiry depends on `last_rx_timestamp` update strategy, and correctness relies on BAID-to-sta/tid mapping invariants being maintained across restart/reconfig.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/agg.h`
Declares the BA reorder data structures and public APIs used by RX paths and BA lifecycle code. `struct iwl_mld_baid_data` is the critical layout: RCU-freed session state, per-queue reorder windows, cacheline-aware `entries[]`, timer metadata, and STA/TID/BAID mapping.

Its integration role is to provide the shared contract for `agg.c` and callers in the MLD RX path. Study note: the alignment/cacheline annotations are performance-motivated and affect memory sizing math in `agg.c`, so header and implementation must stay tightly paired.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.c`
Handles AP/IBSS startup helpers: beacon template creation/update, TIM/TWT/CSA/ECSA offset derivation, beacon rate flag selection, and delayed installation of “early” AP keys once FW multicast/broadcast stations exist. Important entry points are `iwl_mld_update_beacon_template()`, `iwl_mld_start_ap_ibss()`, `iwl_mld_stop_ap_ibss()`, and the early-key helpers.

It integrates mac80211 beacon generation with firmware `BEACON_TEMPLATE_CMD`, link context updates, multicast/broadcast STA setup, P2P context tweaks, and low-latency policy. Risks/study notes: several assumptions are explicit (`IWL_MLD_NON_TRANSMITTING_AP` false, active link already configured, FILS heuristic based on PSC/6 GHz width), and the TIM/IE offset search is byte-walk logic that depends on well-formed beacon IEs.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ap.h`
Public declarations for AP/IBSS helpers, beacon command preparation, rate-flag derivation, and early key staging/freeing. It is a thin API header consumed by AP-facing control paths and debugfs beacon injection helpers.

Integration role is straightforward, but it also exposes which AP behaviors are split into reusable primitives (`set_tim_idx`, `send_beacon_template_cmd`). Low risk; the real semantics live in `ap.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.c`
Small Bluetooth coexistence module: `iwl_mld_send_bt_init_conf()` pushes initial BT coexistence config, and `iwl_mld_handle_bt_coex_notif()` toggles `mld->bt_is_active` based on whether the firmware notification payload is all-zero. It depends on FW coex API headers, host-command transport, and `iwl_mld_emlsr_check_bt()` from MLO code.

Its integration role is state propagation from BT coexistence firmware notifications into higher-level MLO/EMLSR policy. Study note: the “all-zero means BT off” contract is very compact but brittle if the notification layout ever changes.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/coex.h`
Declares the BT coexistence init and notification handlers. It is a narrow API surface between generic MLD initialization/RX dispatch and the coex-specific implementation.

Low risk; useful mainly as a map of where BT state hooks into MLD. No standalone configuration logic lives here.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/constants.h`
Central compile-time tuning constants for MLD behavior: beacon-loss thresholds, power-save timeouts, RSSI thresholds, EMLSR thresholds, FTM defaults, scan timers, and feature toggles such as `IWL_MLD_AUTO_EML_ENABLE`. These constants are consumed broadly across MLD subsystems and effectively encode product policy.

Integration role is cross-cutting configuration without runtime mutability. Study note: there is a duplicate `#define IWL_MLD_PS_SNOOZE_INTERVAL 25`; it is harmless because the value matches, but it is a maintenance smell.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/d3.c`
Implements D3 suspend/resume flows for both “no wowlan” and full WoWLAN/netdetect: notification wait orchestration, wake-reason parsing, wake-packet extraction, GTK/IGTK/BIGTK/PTK sequence recovery, MLO rekey handling, proto offload, pattern programming, and resume reporting back to cfg80211/mac80211. Core structures are `iwl_mld_wowlan_status`, `iwl_mld_resume_data`, and the suspend/resume key iterators.

This is a major integration hub between firmware D3 notifications, scan offload, security key material, mac80211 key state, IPv6/ARP offload, and device power transitions. Risks/study notes: it is highly version-sensitive (`WOWLAN_INFO_NOTIFICATION` v5/v6 conversion), uses mixed error conventions (`1` for recoverable FW/resume failure vs negative errno), assumes only one active link on WoWLAN entry, and contains many security-sensitive PN/rekey transforms that are easy to regress.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/d3.h`
Declares WoWLAN/D3 public entry points and the per-vif cached suspend data structure `iwl_mld_wowlan_data`, including optional IPv6 offload targets and rekey material. It depends on `fw/api/d3.h` and cfg80211/mac80211-facing types.

Its role is the stable interface between generic MLD lifecycle code and the complex D3 implementation in `d3.c`. Study note: `iwl_mld_rekey_data.akm` is stored as `u32` while other fields are endian-tagged, so callers must treat it as host-endian config state.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.c`
Adds a large debugfs control surface for root MLD state, per-vif knobs, per-link directories, and per-link-sta rate/TLC controls. Notable commands include forced NMI/restart, echo, TAS status dump, raw RX packet injection, HE sniffer params, low-latency toggles, beacon IE injection, TWT operations, and MLO scan triggering; many paths send firmware/DHC commands or call directly into RX/scan/AP logic.

This file integrates debugfs with firmware command transport, mac80211 objects, and helper macros from `debugfs.h`. Risks/study notes: many entries are intentionally disruptive, input parsing is manual and brittle, and raw injection paths (`inject_packet`, beacon IE injection) bypass normal validation and are useful research targets for driver test/debug behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/debugfs.h`
Macro-heavy helper layer that generates debugfs `file_operations` wrappers for root-MLD, vif, link, and link-sta objects while routing reads/writes through `wiphy_locked_debugfs_*()` helpers. It also provides object-to-`iwl_mld` adapters such as `iwl_mld_from_vif()` and `iwl_mld_from_link_sta()`.

Its integration role is boilerplate elimination and lock-context normalization for `debugfs.c`. Study note: the macros hide a lot of control flow and object typing, so debugging open/read/write behavior usually requires expanding these wrappers mentally alongside the concrete handler in `debugfs.c`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.c`
Implements PMSR/FTM initiator support: request translation into `TOF_RANGE_REQ_CMD`, per-peer target/channel/flag setup, notification parsing, cfg80211 result reporting, and restart cleanup. Key entry points are `iwl_mld_ftm_start()`, `iwl_mld_handle_ftm_resp_notif()`, and `iwl_mld_ftm_restart_cleanup()`, with policy defaults drawn from `constants.h`.

It integrates cfg80211 FTM requests with firmware location APIs and MLD association/link state. Risks/study notes: only one request is serialized at a time, several features remain `TODO` or approximate (secured ranging, AP timestamp conversion, hardcoded beacon interval, no explicit unprotected debugfs support), and channel-width/format mapping is strict and rejects unsupported configs.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/ftm-initiator.h`
Defines the tiny state container `struct ftm_initiator_data` and declares the FTM start/notification/cleanup APIs. The stored fields show the lifetime model clearly: one active cfg80211 request, its requesting `wireless_dev`, and per-peer response counters used as burst indexes.

Integration-wise this is the public seam between generic MLD code and the FTM implementation. Low risk, but the single-request design is a notable architectural constraint.
