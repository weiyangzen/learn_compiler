## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.c`
- Purpose: main MLD TX datapath for iwlwifi, covering TXQ allocation/removal, command building, rate/antenna selection, MPDU/TSO send, and firmware TX completion/BA reclaim handling.
- Important symbols: `iwl_mld_allocate_txq()`/`iwl_mld_add_txq_list()` manage FW queues; `iwl_mld_fill_tx_cmd()` and `iwl_mld_get_offload_assist()` encode TX metadata/checksum offload; `iwl_mld_tx_mpdu()`/`iwl_mld_tx_tso()` are the send path; `iwl_mld_handle_tx_resp_notif()` and `iwl_mld_handle_compressed_ba_notif()` reclaim SKBs and report status.
- Dependencies: heavy use of mac80211 (`ieee80211_txq`, `tx_info`, link/vif state), transport ops (`iwl_trans_*`), firmware command IDs from `fw/api/*`, and local STA/VIF/link helpers from `sta.h`, `iface.h`, `hcmd.h`.
- Integration role: bridges mac80211 TX queues and skb metadata into Intel firmware TX commands, then converts firmware completion notifications back into mac80211 TX status and per-station accounting.
- Risks: concurrency is subtle (`add_txqs_lock`, `tx_request`, RCU arrays, BH disabling); queue-id selection has many vif-type branches and deliberate drops; checksum/TSO logic only supports specific IPv4/IPv6 cases; antenna toggling on failures affects retry behavior and depends on station auth state.
- Study notes: trace `iwl_mld_tx_skb()` end-to-end with `iwl_trans_tx()` and `iwl_trans_reclaim()`; pay attention to `fw_rates_ver_3` conversions and MLO link resolution via `IEEE80211_TX_CTRL_MLO_LINK`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mld/tx.h`
- Purpose: TX-side public header for MLD code, defining queue state and exported helpers used by other MLD components.
- Important symbols: `IWL_MLD_INVALID_QUEUE`, `IWL_MLD_INVALID_DROP_TX`; `struct iwl_mld_txq` stores FW queue id, stop/full state, pending-add list node, and `tx_request` serialization state; `iwl_mld_init_txq()` and `iwl_mld_txq_from_mac80211()` are core helpers.
- Dependencies: includes `mld.h`; assumes `ieee80211_txq->drv_priv` is sized for `struct iwl_mld_txq`.
- Integration role: documents restart-reset semantics via `struct_group(zeroed_on_hw_restart, ...)` and exposes TX queue lifecycle, send, flush, and notification entry points to the rest of MLD.
- Risks/study notes: callers must respect the `allocated` bit before using `fw_id`; the `drv_priv` cast is ABI-sensitive inside the driver and worth checking against TXQ allocation/setup code elsewhere.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/Makefile`
- Purpose: build manifest for the legacy/new MVM driver object and optional subcomponents.
- Important symbols/config: `obj-$(CONFIG_IWLMVM) += iwlmvm.o`; `obj-$(CONFIG_IWLWIFI_KUNIT_TESTS) += tests/`; feature-gated objects for debugfs, LEDs, suspend (`d3.o`), and MEI vendor commands.
- Dependencies: kernel Kbuild config symbols drive inclusion; `subdir-ccflags-y += -I $(src)/../` shares parent include paths.
- Integration role: shows module composition and confirms that files like `binding.c`, `coex.c`, `d3.c`, `debugfs*.c` are all compiled into `iwlmvm.o`.
- Study notes: useful map for locating adjacent logic; MLD support in MVM is split across `mld-*` files rather than replacing classic `tx.o`, `sta.o`, etc.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/binding.c`
- Purpose: manages PHY/MAC binding commands between active interfaces and firmware PHY contexts.
- Important symbols: `iwl_mvm_binding_cmd()` builds `iwl_binding_cmd`; `iwl_mvm_iface_iterator()` collects MAC id/color pairs sharing a PHY context; `iwl_mvm_binding_update()` chooses ADD/MODIFY/REMOVE; `iwl_mvm_get_lmac_id()` selects 2.4 vs 5 GHz LMAC for CDB-capable firmware.
- Dependencies: mac80211 active-interface iteration, firmware capability checks (`BINDING_CDB_SUPPORT`, `CDB_SUPPORT`), and `iwl_mvm_sf_update()` power/save-flow coordination.
- Integration role: keeps firmware binding state aligned when VIFs are added/removed from a PHY context, which is prerequisite for channel context and MAC operation.
- Risks/study notes: `MAX_MACS_IN_BINDING` is enforced with WARNs; binding changes are coupled to SF updates, so failures can block interface transitions. Follow with phy-ctxt/mac-ctxt code when studying setup/teardown flows.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/coex.c`
- Purpose: Bluetooth/Wi-Fi coexistence policy layer, including initial BT config, per-link SMPS/Tx-power reactions, channel inhibition masks, and TX priority decisions.
- Important symbols: `iwl_ci_mask` static CI tables; `iwl_mvm_send_bt_init_conf()` programs BT coexistence mode/modules; `iwl_mvm_bt_notif_per_link()` applies RSSI/SMPS/reduced-Tx-power policy; `iwl_mvm_bt_coex_notif_handle()` computes/sends `BT_COEX_CI`; helpers expose agg-time, MIMO, antenna, TPC, and TX-priority decisions.
- Dependencies: firmware notifications/commands from `fw/api/coex.h`, traffic load (`mvm->tcm`), vif/link state, and constants from `constants.h`.
- Integration role: consumes BT notifications and current interface/channel state to constrain rate control, antenna selection, TX power, and channel planning across the rest of MVM.
- Risks: many policy branches depend on firmware capability/schema version and device family; RCU/mutex comments explicitly note races in TX-path readers; “primary/secondary” CI selection mixes low-latency priority with load heuristics.
- Study notes: pair this with `constants.h` thresholds and places that call `iwl_mvm_bt_coex_*()` from rate control or TX code.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/constants.h`
- Purpose: central compile-time policy constants for MVM power save, BT coexistence, rate scaling, FTM, scan, TWT, and related behaviors.
- Important symbols/config: `IWL_MVM_BT_COEX_*` thresholds/features, `IWL_MVM_RS_*` retry/aggregation knobs, PS timeout values, `IWL_MVM_NON_TRANSMITTING_AP`, `IWL_MVM_AUTO_EML_ENABLE`, and many default booleans.
- Dependencies: included by behavior code such as `coex.c`; some values mirror firmware assumptions or units (`USEC_PER_MSEC`, TU, percentages).
- Integration role: these macros are effectively the default tuning surface for multiple subsystems without runtime parsing.
- Risks/study notes: behavior can change materially from a single constant edit; several values are feature toggles disguised as macros, so grep by name when tracing policy decisions.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/d3.c`
- Purpose: suspend/resume and WoWLAN/D3 flow, including key material programming, D3 firmware switch/reprogram, wake-status parsing, net-detect, and fast suspend/resume.
- Important symbols: `iwl_mvm_wowlan_program_keys()`, `iwl_mvm_wowlan_config_rsc_tsc()`, `iwl_mvm_wowlan_config()` configure security/offload state; `__iwl_mvm_suspend()` and `__iwl_mvm_resume()` are the high-level state machines; `iwl_mvm_wait_d3_notif()` and parsers for WoWLAN status/info notifications translate firmware resume data back into mac80211 state.
- Dependencies: cfg80211/mac80211 WoWLAN APIs, firmware command/version negotiation, key seq/PN bookkeeping, scan offload/netdetect, transport D3 hooks, and many local helpers from the MVM core.
- Integration role: this is the bridge between runtime MVM state and low-power firmware images, preserving association/key state when possible and reconstructing software state on resume.
- Risks: very version- and capability-sensitive; multiple notification formats are supported with manual parsing; key replay counters/PTK/GTK/IGTK/BIGTK handling is security-critical; mutex/RCU/status-bit ordering is complex and errors can force full HW restart.
- Study notes: read in layers: suspend entry, key/offload config, D3 notification wait, wake-reason query, then state restoration. The `unified_image` vs non-unified split is the main architectural fork.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs-vif.c`
- Purpose: per-VIF debugfs controls and reports for power management, beacon filter, low-latency, quota, PHY info, and misc VIF/link diagnostics.
- Important symbols: `iwl_dbgfs_pm_params_*`, `iwl_dbgfs_bf_params_*`, `iwl_dbgfs_low_latency_*`, `iwl_dbgfs_rx_phyinfo_*`, `iwl_dbgfs_quota_min_*`; registration happens in `iwl_mvm_vif_add_debugfs()` and symlink/link helpers.
- Dependencies: `debugfs.h` wrapper macros, `wiphy_locked_debugfs_write()`, MVM power/beacon-filter/quota/low-latency helpers, and VIF/link debug state stored in `struct iwl_mvm_vif`.
- Integration role: exposes runtime tuning and observability hooks per interface, with some writes immediately reprogramming firmware/mac state.
- Risks: user input validation is manual and uneven; many writes take `mvm->mutex` and change live behavior; link-level debugfs support is mostly scaffolding here (`iwl_mvm_debugfs_add_link_files()` is empty).
- Study notes: useful to map which runtime knobs are intended for testing versus persisted driver policy; cross-check file names with the wrapper macros in `debugfs.h`.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.c`
- Purpose: device-wide and link-station debugfs implementation for diagnostics, fault injection, firmware stats, memory/register access, beacon/packet injection, TAS/RFI/LTR config, and other developer hooks.
- Important symbols: many `iwl_dbgfs_*` handlers; notable areas are firmware/temperature control, stats dumps, `mem` raw access, `inject_packet`/`inject_beacon_ie`, `he_sniffer_params`, and link-sta wrappers for `rs_data`/`amsdu_len`; `iwl_mvm_dbgfs_register()` wires entries into debugfs.
- Dependencies: extensive MVM core helpers, transport memory/PRPH access, firmware command/version checks, `debugfs.h` macros, and mac80211 objects for VIF/STA/link-specific files.
- Integration role: this is the operational/debug surface for the driver, often bypassing normal policy paths to inspect or mutate live firmware/driver state.
- Risks: many entries are powerful and potentially destabilizing (`mem`, PRPH, firmware restart/NMI, packet injection); correctness depends on firmware-running checks, locking, and exact payload formats. Some interfaces intentionally support unsupported or force modes for debugging.
- Study notes: separate “safe observability” files from “state mutation / fault injection” files; the wrapper macros and link-sta adapters near the bottom explain how debugfs handlers are parameterized.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/debugfs.h`
- Purpose: macro layer for generating debugfs `file_operations` and write wrappers across MVM-wide, VIF, and link-sta handlers.
- Important symbols: `MVM_DEBUGFS_READ_FILE_OPS`, `MVM_DEBUGFS_WRITE_WRAPPER`, `_MVM_DEBUGFS_READ_WRITE_FILE_OPS`, `_MVM_DEBUGFS_WRITE_FILE_OPS`.
- Dependencies: assumes handler naming conventions like `iwl_dbgfs_<name>_read/write` and Linux debugfs/simple file ops.
- Integration role: removes boilerplate and standardizes copy-from-user buffering for the debugfs implementations in `debugfs.c` and `debugfs-vif.c`.
- Risks/study notes: buffer sizes are compile-time macro arguments, so truncation behavior is defined by each call site; when reading debugfs code, expand these macros mentally to understand actual file ops and wrapper argument types.
