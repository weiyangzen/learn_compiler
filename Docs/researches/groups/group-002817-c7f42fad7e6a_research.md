## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/mvm.h`

Purpose: central private header for the `iwlmvm` opmode. It defines the driver’s core state (`struct iwl_mvm`), per-interface/per-link/per-queue/per-BA-session data structures, capability helpers, constants, status bits, and the cross-file function surface for nearly every MVM subsystem.

Important symbols/configuration:
- `struct iwl_mvm` is the main integration object: transport/fw pointers, mac80211 `hw`, mutex/work items, scan state, NVM, queue state, thermal/PTP/MEI/FTM/RFI/quota/power state, BAID map, PHY contexts, vif maps, and debugfs blobs.
- `struct iwl_mvm_vif` and `struct iwl_mvm_vif_link_info` model per-VIF and per-link state, including AP STA IDs, PHY context assignment, per-link QoS params, low-latency flags, CSA/session protection, WoWLAN rekey/IPv6 offload state, beacon filtering, and debugfs overrides.
- Queue/reorder path types are explicit: `struct iwl_mvm_txq`, `struct iwl_mvm_dqa_txq_info`, `struct iwl_mvm_reorder_buffer`, `struct iwl_mvm_baid_data`.
- Capability/version helpers gate behavior off firmware TLVs or command versions, e.g. `iwl_mvm_has_new_rx_api()`, `iwl_mvm_has_mld_api()`, `iwl_mvm_has_rlc_offload()`, `iwl_mvm_is_lar_supported()`, `iwl_mvm_has_quota_low_latency()`.
- Status and policy enums are pervasive: scan status/type, SMPS request sources, low-latency causes, TDLS channel-switch state, queue status, thermal/power modes.
- `DEFINE_GUARD(mvm, ...)` establishes RAII-style mutex locking for code using `guard(mvm)(mvm)`.

Dependencies:
- Heavy coupling to Linux wireless/mac80211/cfg80211 types, kernel infra (`work_struct`, timers, RCU, debugfs, thermal, PTP), and many iwlwifi internal headers (`fw-api.h`, `fw/runtime.h`, `iwl-trans.h`, `sta.h`, `iwl-nvm-*`, `mei/iwl-mei.h`).
- ABI/version logic depends on firmware command IDs, notification versions, and TLV capability flags.

Integration role:
- This header is the contract tying together `ops.c`, `nvm.c`, `power.c`, `phy-ctxt.c`, `quota.c`, `ptp.c`, `offloading.c`, `rfi.c`, and many other MVM files.
- Most subsystem entry points are declared here: RX handlers, MAC/PHY programming, scan/quota/power/NVM/PTP/RFI/FTM/TDLS/MEI helpers, and mac80211 callbacks.

Risks:
- Concurrency is central and subtle: some fields require `mvm->mutex`, some require `time_event_lock`, some are RCU-protected, some require wiphy+mutex together.
- Many behaviors are firmware-version dependent; wrong version/capability checks can silently select incompatible command layouts.
- `struct iwl_mvm` is very large and cross-cutting, so lifecycle/reset bugs can easily leak across subsystems.

Study notes:
- Read this header as a subsystem map first: `iwl_mvm`, `iwl_mvm_vif`, `iwl_mvm_vif_link_info`, queue/BAID structs, then the inline capability helpers.
- Pay attention to comments documenting lock rules and semantic fields like `fw_link_id`, `low_latency`, `phy_ctxt`, `scan_status`, and `status` bits.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/nvm.c`

Purpose: reads NVM/OTP sections from firmware, optionally overlays an external NVM file, parses the sections into `struct iwl_nvm_data`, can write stored NVM sections back to the NIC, and handles MCC/regulatory update commands.

Important symbols/configuration:
- `IWL_NVM_DEFAULT_CHUNK_SIZE` is 2 KiB; all NVM read/write transfers are chunked.
- `iwl_nvm_write_chunk()` / `iwl_nvm_read_chunk()` send `NVM_ACCESS_CMD` with `NVM_WRITE_OPCODE`/`NVM_READ_OPCODE` and validate FW responses.
- `iwl_nvm_read_section()` loops until a short read, guards EEPROM-size overflow, and applies `iwl_nvm_fixups()`.
- `iwl_parse_nvm_sections()` enforces mandatory sections based on `trans->cfg->nvm_type` and selects section pointers for `iwl_parse_nvm_data()`.
- `iwl_nvm_init()` allocates a staging buffer, reads all sections, populates `mvm->nvm_sections[]`, fills debugfs blobs, optionally calls `iwl_read_external_nvm()`, then sets `mvm->nvm_data`.
- `iwl_mvm_update_mcc()` sends `MCC_UPDATE_CMD` and normalizes multiple response versions (`v8`, `v4`, `v3`) into an allocated `iwl_mcc_update_resp_v8`-shaped buffer.

Dependencies:
- Uses `iwl_mvm_send_cmd()`, transport config (`eeprom_size`, `nvm_hw_section_num`, `nvm_type`), firmware capability/version lookup, NVM parsing/fixup utilities, and cfg80211 regulatory helpers.
- MCC/regdomain flow depends on `iwl_mvm_is_lar_supported()`, `iwl_mvm_get_regdomain()`, `iwl_mvm_get_current_regdomain()`, `iwl_bios_get_mcc()`, and SAR profile lookup.

Integration role:
- `iwl_nvm_init()` is part of driver bring-up from `ops.c`; success populates `mvm->nvm_data`, which many capability helpers and runtime decisions depend on.
- `iwl_mvm_init_mcc()` and `iwl_mvm_rx_chub_update_mcc()` integrate NVM/LAR state with cfg80211 regulatory state and firmware MCC notifications.

Risks:
- Response-version handling is strict; wrong payload length checks or mismatched struct sizes would corrupt regulatory data handling.
- `size_read + offset + length` overflow protection matters for older EEPROM-style devices.
- The read path applies `iwl_nvm_fixups()` twice: once on the aggregated section buffer and once on the duplicated per-section buffer. That is visible behavior worth validating if fixups are not idempotent.

Study notes:
- The main control flow is `iwl_nvm_init()` -> section reads -> optional external NVM -> `iwl_parse_nvm_sections()`.
- For regulatory work, track the split between “query/set MCC in firmware” (`iwl_mvm_update_mcc`) and “install regdomain into cfg80211” (`iwl_mvm_init_mcc`, `iwl_mvm_rx_chub_update_mcc`).

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/offloading.c`

Purpose: builds and sends the protocol offload command used for WoWLAN/D3 ARP/IPv6 Neighbor Solicitation/BTM offload, plus writes QoS sequence state for WoWLAN resume.

Important symbols/configuration:
- `iwl_mvm_set_wowlan_qos_seq()` stores QoS sequence numbers minus `0x10` because firmware increments before use while the host stores the next value to use.
- `iwl_mvm_send_proto_offload()` selects one of four command layouts (`v1`, `v2`, `v3_small`, `v4`) based on firmware flags and command version.
- IPv6 offload construction is heavily feature-gated:
  - new NS offload layouts use `iwl_ns_config` + `iwl_targ_addr`,
  - older layouts copy raw IPv6 addresses into fixed arrays.
- Tentative IPv6 addresses are skipped only when NS offload is enabled, to avoid RFC4862 violations while still waking the host when offload is disabled.
- Common enable bits include `IWL_D3_PROTO_OFFLOAD_ARP`, `IWL_D3_PROTO_IPV4_VALID`, `IWL_D3_PROTO_IPV6_VALID`, `IWL_D3_PROTO_OFFLOAD_NS`, and optionally `IWL_D3_PROTO_OFFLOAD_BTM`.

Dependencies:
- Reads per-interface IPv6/offload state from `struct iwl_mvm_vif` and `ieee80211_vif`.
- Uses kernel IPv6 helpers like `addrconf_addr_solict_mult()` and firmware capability flags from `ucode_capa.flags`.

Integration role:
- Called during suspend/WoWLAN configuration to push host-offload settings into firmware.
- Bridges Linux netdev/mac80211 address state into firmware-specific protocol offload formats.

Risks:
- Layout/version selection is delicate; `ver < 4` on the large v4 path changes the data pointer and size because older firmware lacks `sta_id` in the command prefix.
- The loop writing `addrs[i]` while skipping tentative addresses leaves gaps if addresses are skipped; that is intentional in code shape but worth checking against FW expectations.
- Only `arp_addr_list[0]` is used for IPv4 offload.

Study notes:
- Read the function by capability branch first; each branch defines a different ABI.
- The command’s “enabled” bitmap is assembled independently of the chosen struct layout.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ops.c`

Purpose: module/opmode entrypoint and glue layer. It registers the MVM opmode, initializes/shuts down `struct iwl_mvm`, configures transport-facing callbacks, dispatches firmware RX notifications, manages MEI/CSME integration, and handles error/reset/rfkill/device lifecycle hooks.

Important symbols/configuration:
- `iwlmvm_mod_params.power_scheme` is the exposed module parameter defined here.
- `iwl_op_mode_mvm_start()` is the main bring-up path: allocates `ieee80211_hw`, initializes `mvm`, selects MLD vs non-MLD ops, derives rate API version consistency, configures transport fields, allocates scan command buffer, initializes thermal/time sync/MEI, and calls `iwl_mvm_start_get_nvm()` then `iwl_mvm_start_post_nvm()`.
- `iwl_mvm_start_get_nvm()` prefers MEI-provided NVM when CSME owns the NIC, else starts HW, runs init ucode, initializes MCC/LAR, then stops the device again.
- RX dispatch is table-driven via `iwl_mvm_rx_handlers[]`, where each handler includes command ID, minimum payload size, and execution context (`SYNC`, `ASYNC_LOCKED`, `ASYNC_UNLOCKED`, `ASYNC_LOCKED_WIPHY`).
- Async notifications are copied into `struct iwl_async_handler_entry` and drained by worker/wiphy_work paths.
- Error/debug plumbing includes sanitize hooks (`iwl_mvm_sanitize_ops`) to scrub keys/secret memory from dumps.

Dependencies:
- Sits on all major subsystems: transport, fw runtime, notification wait, rate control, NVM, thermal, phy db, scan, mac80211 registration, MEI callbacks, debug infrastructure.
- Uses many helper APIs declared in `mvm.h` and surrounding iwlwifi code.

Integration role:
- This is the MVM opmode’s control plane. It ties transport callbacks to mac80211-facing logic and orchestrates lifecycle from module load through firmware RX, restart, and unload.
- It exposes the command-name arrays (`iwl_mvm_groups`) used for debugging/KUnit.

Risks:
- RX handler context choice is correctness-critical; wrong classification can deadlock on `mvm->mutex`/wiphy lock or race against teardown.
- Bring-up has multiple ownership modes (normal vs CSME-owned), so partial initialization states are valid and must be cleaned carefully.
- Rate API version checks are defensive; mixed-version firmware support is rejected early.
- Queue-stop/wake logic depends on queue-to-sta/tid mappings and has separate old/new TX API behavior.

Study notes:
- Best reading order: module init/exit, `iwl_op_mode_mvm_start()`, `iwl_mvm_start_get_nvm()`, RX handler table, async worker machinery, then stop/error/reset paths.
- The RX table is a useful subsystem index for firmware notifications actually consumed by MVM.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/phy-ctxt.c`

Purpose: builds and applies PHY context commands, maps cfg80211 channel definitions into firmware channel/control-position encodings, and manages PHY context reference counting plus RLC configuration.

Important symbols/configuration:
- `iwl_mvm_get_channel_width()` converts `nl80211_chan_width` to firmware `IWL_PHY_CHANNEL_MODE*` values, including 320 MHz support.
- `iwl_mvm_get_ctrl_pos()` encodes control-channel offset relative to `center_freq1` into firmware bit layout.
- `iwl_mvm_phy_ctxt_cmd_data_v1()` and `iwl_mvm_phy_ctxt_cmd_data()` build old/new PHY context payloads; version choice is in `iwl_mvm_phy_ctxt_apply()`.
- `iwl_mvm_phy_ctxt_set_rxchain()` computes RX-chain info from static/dynamic chain counts and may force 2-chain diversity if `iwl_mvm_rx_diversity_allowed()`.
- `iwl_mvm_phy_send_rlc()` sends `RLC_CONFIG_CMD` only for supported command versions and only when not offloaded/disabled.
- `iwl_mvm_phy_ctxt_add()`, `changed()`, `ref()`, `unref()` manage lifecycle and state fields `channel`, `width`, `center_freq1`, `ref`.

Dependencies:
- Relies on firmware command versions for both `PHY_CONTEXT_CMD` and `RLC_CONFIG_CMD`.
- Uses helpers from `mvm.h` for channel-info packing, antenna masks, lmac selection, RX diversity, and capability gating.

Integration role:
- Used by MAC/link/channel-context code to create/update/remove firmware PHY contexts corresponding to mac80211 channel contexts.
- `iwl_mvm_phy_ctx_count()` inspects active interfaces to count bindings currently backed by PHY contexts.

Risks:
- PHY context ABI is version-sensitive; unsupported `PHY_CONTEXT_CMD` versions return `-EOPNOTSUPP`.
- Band changes under CDB support require remove-then-add semantics instead of modify; missing that would leave firmware state inconsistent.
- `iwl_mvm_phy_ctxt_unref()` removes with a synthesized 20 MHz chandef, so callers rely on firmware remove semantics rather than full previous configuration.

Study notes:
- The core path is `*_apply()` with a split between v1 and newer command formats.
- RLC is logically separate from PHY context creation and may be resent on unchanged channels when only chain configuration changes.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/power.c`

Purpose: manages device/MAC power-save configuration, U-APSD policy, beacon filtering / beacon abort configuration, WoWLAN power settings, and per-interface PM eligibility.

Important symbols/configuration:
- `iwl_mvm_power_build_cmd()` assembles `iwl_mac_power_cmd`: keep-alive, PS enable bits, SMPS enable, skip-DTIM policy, RX/TX timeout selection, LPRX, and U-APSD/snooze settings.
- `iwl_mvm_power_configure_uapsd()` computes AC flags, QNDP TID, snooze thresholds/windows, and different timeout profiles for D3 vs normal runtime.
- `iwl_mvm_power_allow_uapsd()` rejects U-APSD for misbehaving APs, some P2P/oppps cases, unsupported SCM U-APSD, or incompatible concurrent interface topologies.
- Beacon filter helpers: `iwl_mvm_enable_beacon_filter()`, `iwl_mvm_disable_beacon_filter()`, `_iwl_mvm_enable_beacon_filter()`, `iwl_mvm_power_set_ba()`.
- PM topology logic is in `iwl_mvm_power_set_pm()`: it inspects active BSS/P2P/AP/monitor interfaces and allows PM only in specific single-channel / multi-channel combinations.
- Device-level power state is updated by `iwl_mvm_power_update_device()`, while MAC-level state is pushed by `iwl_mvm_power_update_mac()` and `iwl_mvm_power_update_ps()`.

Dependencies:
- Consumes mac80211 vif/bss/QoS state, `iwlmvm_mod_params.power_scheme`, firmware capability/version checks, and per-vif debugfs overrides.
- Uses beacon filter command ABI and status bit `IWL_MVM_STATUS_IN_D3`.

Integration role:
- Connects runtime interface topology and policy knobs to firmware power commands.
- Also tracks and reacts to firmware U-APSD misbehaving-AP notifications by pinning AP addresses in `uapsd_misbehaving_ap_addr`.

Risks:
- PM/U-APSD enablement depends on many interacting conditions; regressions here can cause missed wakeups, poor latency, or excess power use.
- `iwl_mvm_power_set_pm()` is topology-heavy and assumes only certain interface multiplicities; behavior with newer MLO patterns should be checked carefully.
- Debugfs overrides can bypass normal invariants.

Study notes:
- Separate three layers when reading: device-wide PS (`POWER_TABLE_CMD`), per-MAC power command (`MAC_PM_POWER_TABLE`), and beacon filter/abort state.
- The active-interface iterators are key to understanding policy decisions.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/ptp.c`

Purpose: implements PTP/PHC support for iwlwifi by converting the device GP2 clock into adjusted nanoseconds, registering a PHC clock, exposing cross-timestamps, and tracking GP2 wraparound/frequency adjustment.

Important symbols/configuration:
- Core constants: `IWL_PTP_GP2_WRAP`, `SCALE_FACTOR`, `IWL_PTP_WRAP_THRESHOLD_USEC`, `IWL_PTP_GET_CROSS_TS_NUM`.
- `iwl_mvm_ptp_update_new_read()` updates `last_gp2` and `wrap_counter`, distinguishing wraparound from stale reads.
- `iwl_mvm_ptp_get_adj_time()` converts base GP2 time to adjusted nanoseconds using `scale_update_gp2`, `scale_update_adj_time_ns`, `scaled_freq`, and `delta`.
- Cross-timestamp acquisition has two paths:
  - `iwl_mvm_get_crosstimestamp_fw()` uses firmware synced-time command,
  - `iwl_mvm_phc_get_crosstimestamp_loop()` samples host/device times repeatedly and keeps the smallest observed delta.
- PTP clock ops are `getcrosststamp`, `adjfine`, `adjtime`, `gettime64`, `settime64` (unsupported).
- `iwl_mvm_ptp_init()` registers `ptp_clock_info` as `"iwlwifi-PTP"`; `iwl_mvm_ptp_remove()` unregisters it and clears state.

Dependencies:
- Uses `iwl_mvm_send_cmd()` for synced-time firmware requests, `iwl_mvm_get_sync_time()` / `iwl_mvm_get_systime()` for local sampling, Linux PTP APIs, and firmware capability `IWL_UCODE_TLV_CAPA_SYNCED_TIME`.

Integration role:
- Provides hardware timestamping support to upper layers via PHC registration, backed by firmware or register-based device time.
- Lives off `mvm->ptp_data` defined in `mvm.h`.

Risks:
- Wraparound handling is stateful and only approximate; stale GP2 vs wraparound discrimination uses a threshold heuristic.
- `adjfine()` resets `wrap_counter` and `delta` after recalculating the reference point; ordering is important and explicitly documented.
- Logging is verbose (`IWL_INFO` in crosstimestamp path), which may matter in frequent timestamp queries.

Study notes:
- The time model is “device GP2 in usec, scaled into ns, plus offset and frequency adjustment”.
- Read `iwl_mvm_ptp_get_adj_time()` and `iwl_mvm_ptp_adjfine()` together; they define the clock discipline behavior.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/quota.c`

Purpose: computes and uploads firmware time quotas for active bindings/PHY contexts, with special handling for a single low-latency binding and optional debugfs minimum quotas.

Important symbols/configuration:
- `QUOTA_100` is `IWL_MVM_MAX_QUOTA`; `QUOTA_LOWLAT_MIN` reserves a minimum percentage for low-latency mode.
- `struct iwl_mvm_quota_iterator_data` accumulates active interface counts, binding colors, low-latency presence, and debugfs quota minima per binding.
- `iwl_mvm_quota_iterator()` filters to active station/AP/adhoc/monitor interfaces, maps them to `deflink.phy_ctxt->id`, and records per-binding demand.
- `iwl_mvm_update_quotas()` skips work when firmware has dynamic quota support or during HW restart, then:
  - counts active MACs,
  - optionally reserves `QUOTA_LOWLAT_MIN` for the only low-latency binding,
  - otherwise splits quota evenly,
  - applies remainder to the first valid binding,
  - compares with `mvm->last_quota_cmd` and suppresses insignificant changes unless forced.

Dependencies:
- Depends on binding/PHY context identity through `deflink.phy_ctxt`.
- Uses `iwl_mvm_quota_cmd_size()` / `iwl_mvm_quota_cmd_get_quota()` helpers from `mvm.h` to abstract command version differences.

Integration role:
- Part of runtime airtime scheduling between interfaces/bindings; likely triggered after interface/link/power/latency topology changes.
- Persists last-sent quotas in `mvm->last_quota_cmd` to avoid expensive firmware churn.

Risks:
- Logic assumes current “PHY ID == binding ID”.
- Only the single-low-latency-binding case gets special reservation; multiple low-latency bindings fall back to equal split.
- Remainder assignment to the first binding is simple but may bias results slightly.

Study notes:
- This file is policy, not just packing: understand the low-latency reservation rule before the command layout details.
- The “don’t resend practically unchanged quotas” optimization is intentional and part of runtime stability.

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rfi.c`

Purpose: defines a default RFI mitigation lookup table, provides commands to push/query RFI frequency configuration, and logs firmware RFI deactivation notifications.

Important symbols/configuration:
- `iwl_rfi_table[]` is a static LUT mapping DDR frequencies (scaled in 16.666 MHz units) to channel/band exclusion entries.
- `iwl_rfi_supported()` currently hard-disables the feature by always returning `false`, with a comment saying platform bugfix detection is not implemented yet.
- `iwl_rfi_send_config_cmd()` fills `iwl_rfi_config_cmd` from the default table or caller-provided table, sets `oem=1` for custom tables, and sends `RFI_CONFIG_CMD`.
- `iwl_rfi_get_freq_table()` sends `RFI_GET_FREQ_TABLE_CMD`, validates exact payload size, and returns a duplicated response buffer.
- `iwl_rfi_deactivate_notif_handler()` logs the FW-provided deactivation reason.

Dependencies:
- Uses system-group firmware commands and `struct iwl_rfi_*` APIs from firmware headers.
- Locks with `mvm->mutex` around config send.

Integration role:
- Minimal subsystem wrapper for a currently disabled feature; hooks exist in `mvm.h` and RX handler registration in `ops.c`.
- Default table encodes platform/board-specific interference knowledge for future enablement.

Risks:
- Since `iwl_rfi_supported()` is hardcoded false, command/query functions return `-EOPNOTSUPP` unless that gate changes.
- The default LUT is data-heavy and easy to misedit; correctness depends on exact channel/band encoding.

Study notes:
- Treat this as dormant infrastructure: the interesting part is the table format and command plumbing, not active runtime behavior.
- If enablement work happens later, `iwl_rfi_supported()` is the first switch to revisit.
