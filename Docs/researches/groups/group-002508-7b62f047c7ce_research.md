## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.c`
- Purpose: core VF lifecycle/state library for SR-IOV in the `ice` driver. It manages VF lookup/refcounting, reset orchestration, VSI rebuild/reconfig, host-persistent VF settings, spoof checking, promisc state, and control-VSI helpers.
- Important symbols: `ice_get_vf_by_id`/`ice_put_vf` wrap RCU + `kref`; `ice_reset_vf` and `ice_reset_all_vfs` are the main reset paths; `ice_vf_rebuild_host_cfg` reapplies MAC/VLAN/rate/spoofchk/trust after reset; `ice_initialize_vf_entry` seeds per-VF defaults; `ice_vsi_apply_spoofchk` toggles VLAN and MAC anti-spoof via VSI context.
- Dependencies: heavy coupling to PF/VSI/filter/mailbox/eSwitch/LAG code via helpers like `ice_vsi_cfg`, `ice_fltr_add_mac`, `ice_mbx_*`, `ice_eswitch_*`, `ice_set_*_bw_limit`, `ice_vc_set_default_allowlist`, and VF-specific ops in `vf->vf_ops`.
- Integration role: this is the central bridge between virtchnl-facing VF management and lower-level hardware/VSI primitives. Other virtualization files appear to rely on it for “is VF usable?”, “reset this VF”, “rebuild its persistent admin config”, and “translate PF policy into VF-visible state”.
- Risks: concurrency is delicate: RCU + refcount lifetime, `pf->vfs.table_lock`, `vf->cfg_lock`, and `pf->lag_mutex` all interact around reset paths. Several helpers intentionally continue after partial failure, which preserves progress but can leave a VF disabled or partially restored. Host config replay is best-effort; failures only log.
- Study notes: track the reset sequence in order: notify -> disable/init bits -> hardware trigger -> queue shutdown -> mailbox/promisc/FDIR cleanup -> VSI rebuild/reconfig -> host config replay -> state re-enable. Also note the split between public API in `ice_vf_lib.h` and virtualization-only helpers in the private header.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.h`
- Purpose: public VF library interface plus core VF data structures, state bits, capability bits, iterators, and `CONFIG_PCI_IOV` stubs.
- Important symbols: `struct ice_vf` is the central per-VF object; `struct ice_vf_ops` abstracts hardware-generation-specific reset/mailbox behavior; `struct ice_vfs` owns the VF hash table; `ICE_VF_STATE_*` and `ICE_VF_RESET_*` control runtime behavior.
- Dependencies: pulls in `virtchnl`, flow/FDIR types, VLAN ops, devlink, PCI, bitmaps, and hashtable infrastructure.
- Integration role: defines the ABI inside the driver for all VF-aware code. The inline accessors for port VLAN and LLDP state are widely reusable and encode policy such as “LLDP enabled only if trusted and LLDP MAC count is non-zero”.
- Risks: large `struct ice_vf` mixes lifetime-managed pointers, runtime flags, filter/rate/VLAN state, mailbox state, and devlink data; callers must respect lock/refcount rules documented around the hash table iterators and `ice_get_vf_by_id`.
- Study notes: `ice_for_each_vf` requires `table_lock`; `ice_for_each_vf_rcu` requires `rcu_read_lock()` and non-sleeping loops. The non-IOV stubs matter because they shape how the rest of the driver compiles out virtualization support cleanly.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib_private.h`
- Purpose: private declarations for `ice_vf_lib.c` helpers that are only valid in virtualization-only build paths.
- Important symbols: setup/teardown helpers (`ice_initialize_vf_entry`, `ice_deinitialize_vf_entry`), readiness/state checks, spoofchk application, control-VSI helpers, and VSI invalidation/release helpers.
- Dependencies: directly includes `ice_vf_lib.h` and assumes `CONFIG_PCI_IOV`; the `#warning` documents that including it from unconditional compilation units is wrong.
- Integration role: keeps `ice_vf_lib.h` smaller by separating public VF APIs from internal virtualization plumbing used by other `ice-$(CONFIG_PCI_IOV)` objects.
- Risks: the guard is advisory, not enforcement; misuse from a file compiled without SR-IOV support would be a build/config bug.
- Study notes: this header is a map of which `ice_vf_lib.c` routines are treated as cross-file internals rather than driver-wide public APIs.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.c`
- Purpose: VF mailbox transport helpers plus malicious-VF mailbox flood detection state machine.
- Important symbols: `ice_aq_send_msg_to_vf` wraps the AQ send opcode; `ice_conv_link_speed_to_virtchnl` maps hardware speed encoding to virtchnl-visible values; `ice_mbx_vf_state_handler` drives the snapshot/traverse/detect state machine; `ice_mbx_vf_clear_cnt_e830` and `ice_mbx_vf_dec_trig_e830` manage E830 in-flight mailbox counters.
- Dependencies: admin queue/control queue types, mailbox queue state in `struct ice_hw`, and per-VF tracking nodes in `struct ice_mbx_vf_info`.
- Integration role: this code backs PF<->VF messaging and provides rate-based abuse detection based on a static snapshot of pending mailbox entries during interrupt handling.
- Risks: the detection algorithm is stateful and requires callers to reset snapshot/VF tracking at the right times; otherwise counts can drift. Threshold/watermark validation is strict and returns `-EINVAL` early. The “first report only” behavior means later repeated abuse is intentionally suppressed unless the VF state is cleared.
- Study notes: the algorithm is easier to follow as three states: `NEW_SNAPSHOT` captures bounds, `TRAVERSE` just walks, `DETECT` increments per-VF counters and reports once `ICE_ASYNC_VF_MSG_THRESHOLD` is reached.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_mbx.h`
- Purpose: declarations for VF mailbox helpers and compile-out stubs when SR-IOV is disabled.
- Important symbols: `ICE_ASYNC_VF_MSG_THRESHOLD` is the abuse threshold; exported APIs cover AQ send, link-speed conversion, E830 mailbox counters, state handler, and snapshot/VF-info initialization.
- Dependencies: `ice_type.h` and `ice_controlq.h`.
- Integration role: the header exposes the mailbox pieces needed by VF management and mailbox interrupt processing without leaking implementation details.
- Risks: the non-IOV stub surface is asymmetric; only a subset of functions are stubbed here, so consumers still need to be in the right config blocks.
- Study notes: compare this header with `ice_vf_lib.h`: mailbox transport and mailbox-abuse tracking are intentionally split from general VF lifecycle code.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.c`
- Purpose: installs VF-specific VLAN-operation tables onto a VSI, adapting behavior for port VLAN, DVM vs SVM, and legacy VF offload capability levels.
- Important symbols: `ice_vf_vsi_init_vlan_ops`, `ice_vf_vsi_enable_port_vlan`, `ice_vf_vsi_disable_port_vlan`, and legacy-mode helpers `ice_vf_vsi_cfg_dvm_legacy_vlan_mode` / `ice_vf_vsi_cfg_svm_legacy_vlan_mode`.
- Dependencies: generic VLAN-lib functions from `ice_vsi_vlan_lib.c`, VLAN-mode detection from `ice_vlan_mode.h`, and PF flags such as `ICE_FLAG_VF_VLAN_PRUNING`.
- Integration role: this is the policy layer deciding which generic VLAN primitive a VF VSI is allowed to use. It reshapes the operation table instead of scattering mode checks at every call site.
- Risks: several ops become no-ops intentionally for compatibility, which can hide requested behavior from older VFs while still returning success. Port-VLAN mode forbids disabling RX filtering by replacing the op.
- Study notes: distinguish “capability plumbing” from “actual hardware change”: this file mostly swaps function pointers; the real VLAN/VSI context programming lives in `ice_vsi_vlan_lib.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_vsi_vlan_ops.h`
- Purpose: declarations for VF VSI VLAN-op setup helpers.
- Important symbols: legacy mode configuration helpers are always declared; `ice_vf_vsi_init_vlan_ops` / enable/disable port-VLAN helpers are compiled out to empty inlines without `CONFIG_PCI_IOV`.
- Dependencies: `ice_vsi_vlan_ops.h` and forward declaration of `struct ice_vsi`.
- Integration role: narrow interface for VF-specific VLAN op table initialization.
- Risks: behavior differs by build config; callers relying on side effects must already be inside VF-capable code.
- Study notes: this header is tiny because the interesting behavior is in op-table composition, not in exposed types.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan.h`
- Purpose: small shared VLAN value type.
- Important symbols: `struct ice_vlan { tpid, vid, prio; }` and `ICE_VLAN(...)` convenience macro.
- Dependencies: only `linux/types.h` and `ice_type.h`.
- Integration role: common value object passed through VLAN ops, prune-filter helpers, and port-VLAN configuration routines.
- Risks: none in this file itself; validation is deferred to callers/helpers.
- Study notes: TPID awareness is explicit here, which matters because DVM code supports multiple outer-tag ethertypes, not just `0x8100`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.c`
- Purpose: detect, set, cache, and post-configure single VLAN mode (SVM) vs double VLAN mode (DVM/QinQ) at the device level.
- Important symbols: `ice_is_dvm_ena` reads cached state; `ice_set_vlan_mode` prefers DVM and falls back to SVM; `ice_post_pkg_dwnld_vlan_mode_cfg` caches the final mode after DDP download; helper tables `ice_dvm_dflt_recipes[]` rewrite default switch recipes for DVM.
- Dependencies: AQ commands for get/set VLAN mode, package metadata upload, recipe update helpers, port parameter configuration, boost TCAM setup, and device debug logging.
- Integration role: this is the mode-selection control plane that other VLAN code consults. It hides the firmware/DDP compatibility checks and the extra recipe mutations DVM requires.
- Risks: DVM support depends on both DDP and FW; failures silently fall back to SVM in `ice_set_vlan_mode`. Cached mode assumes runtime immutability after initialization. Recipe-update failures can block DVM even if detection succeeded.
- Study notes: follow the flow in three phases: capability check (`ice_is_dvm_supported`), mode programming (`ice_set_dvm`/`ice_set_svm`), then post-download cache/notification (`ice_post_pkg_dwnld_vlan_mode_cfg`).

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vlan_mode.h`
- Purpose: public interface for VLAN mode queries and initialization-time configuration.
- Important symbols: `ice_is_dvm_ena`, `ice_set_vlan_mode`, `ice_post_pkg_dwnld_vlan_mode_cfg`.
- Dependencies: forward declaration of `struct ice_hw`.
- Integration role: lets other subsystems gate behavior on cached DVM state without knowing AQ/package details.
- Risks: callers must understand `ice_is_dvm_ena` is a cached runtime property, not a capability query.
- Study notes: treat this as the top-level switch that determines whether inner or outer VLAN ops are the “compatible” path.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.c`
- Purpose: concrete VLAN/VSI context manipulation library for add/remove filters, VLAN stripping/insertion, RX/TX filtering, and inner/outer port-VLAN programming.
- Important symbols: `ice_vsi_add_vlan`/`ice_vsi_del_vlan`; inner VLAN insertion/stripping helpers; `ice_vsi_ena_rx_vlan_filtering` / `ice_vsi_ena_tx_vlan_filtering`; outer-tag operations; `ice_vsi_set_inner_port_vlan`, `ice_vsi_set_outer_port_vlan`, and `ice_vsi_clear_port_vlan`.
- Dependencies: filter helpers (`ice_fltr_add_vlan`, `ice_fltr_remove_vlan`), VSI context updates via `ice_update_vsi`, VLAN-mode check `ice_is_dvm_ena`, and many AQ flag bitfields.
- Integration role: this file is the implementation beneath the op tables in `ice_vsi_vlan_ops.c` and `ice_vf_vsi_vlan_ops.c`. It is where policy turns into actual VSI context mutations and prune/filter state.
- Risks: several operations intentionally preserve or restore subsets of VLAN context; missing a field can cause subtle mode drift. Port-VLAN configuration saves/restores only selected VLAN-related fields. Some operations return success without changing hardware when a port VLAN is set.
- Study notes: separate three concerns while reading: prune filters (`num_vlan`, add/del), hardware descriptor behavior (strip/insert), and port-based VLAN mode (context save/restore plus forced pruning/insertion semantics).

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_lib.h`
- Purpose: declarations for concrete VLAN/VSI context operations and the small saved-state struct `ice_vsi_vlan_info`.
- Important symbols: `struct ice_vsi_vlan_info` stores saved `sw_flags2`, `inner_vlan_flags`, and `outer_vlan_flags`; API covers filter ops, strip/insert ops, per-direction filtering, and port-VLAN routines.
- Dependencies: `ice_vlan.h` and forward declaration of `struct ice_vsi`.
- Integration role: shared implementation surface for PF/VF/SF VLAN-op tables.
- Risks: the saved-state struct is intentionally minimal; readers should verify which VSI context fields are preserved across port-VLAN mode transitions.
- Study notes: this header is the checklist of low-level primitives available to op-table composition layers.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.c`
- Purpose: common dispatcher that initializes inner/outer VLAN op tables per VSI type and provides a compatibility accessor based on VLAN mode.
- Important symbols: `ops_unsupported` default table returning `-EOPNOTSUPP`; `ice_vsi_init_vlan_ops`; `ice_get_compat_vsi_vlan_ops`.
- Dependencies: PF/VF/SF-specific VLAN-op initializers and VLAN mode cache via `ice_is_dvm_ena`.
- Integration role: centralizes per-VSI-type VLAN API wiring. Callers that do not care about inner-vs-outer details can use `ice_get_compat_vsi_vlan_ops`.
- Risks: unsupported ops fail at runtime rather than compile time by design. `ice_get_compat_vsi_vlan_ops` hides DVM/SVM differences, which is useful but can obscure whether an operation is acting on inner or outer tagging.
- Study notes: this file is mostly dispatch/policy glue; real behavior lives in type-specific op initializers and `ice_vsi_vlan_lib.c`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vsi_vlan_ops.h`
- Purpose: defines the VLAN-ops interface used by VSI code.
- Important symbols: `struct ice_vsi_vlan_ops` function-pointer table for add/del, strip/insert, RX/TX filtering, and port VLAN set/clear; declarations for initializer and compatibility accessor.
- Dependencies: `ice_type.h` and `ice_vsi_vlan_lib.h`.
- Integration role: this is the abstraction boundary that lets PF/VF/SF VSI code share call sites while using different implementations or unsupported stubs.
- Risks: interface growth requires updating `ops_unsupported` as noted in the `.c` file, otherwise newly added function pointers could be left uninitialized.
- Study notes: understanding this struct makes the VLAN subsystem easier: most higher-level code operates through this vtable.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_xsk.c`
- Purpose: AF_XDP zero-copy support for `ice`, including pool setup, Rx buffer allocation, zero-copy Rx/XDP execution, XSK Tx production/completion, queue-vector IRQ helpers, and wakeup handling.
- Important symbols: `ice_xsk_pool_setup`; `ice_clean_rx_irq_zc`; `ice_alloc_rx_bufs_zc`; `ice_xmit_zc`; `ice_xsk_wakeup`; cleanup helpers for Rx and XDP rings; queue-vector helpers `ice_qvec_*`.
- Dependencies: XDP/AF_XDP core (`xsk_buff_pool`, `xdp_buff`, `xdp_do_redirect`, `xsk_tx_*`), driver rings/descriptors, and normal `ice` queue control helpers such as `ice_qp_dis`, `ice_qp_ena`, `ice_release_rx_desc`, `ice_finalize_xdp_rx`.
- Integration role: this file is the main fast path for zero-copy AF_XDP on supported VSIs. It coordinates descriptor ownership between hardware, XSK pool, XDP program, and skb fallback.
- Risks: ring accounting and wrap logic are intricate. `ice_fill_rx_descs` uses `xsk_buff_xdp_get_dma(*xdp)` inside a loop without indexing, which is worth checking carefully because it looks like it may repeatedly use the same pointer unless the API updates `*xdp` through the batch buffer as expected. Error paths try to restart queues after pool changes, but partial failures can still leave wakeup/NAPI behavior subtle.
- Study notes: read the Rx path as: pull completed descs -> assemble multi-buffer packet -> run XDP -> either redirect/tx/consume or build skb -> replenish descriptors -> update need-wakeup. The Tx path is separate: consume XSK Tx descriptors, emit HW Tx descriptors, then reclaim completions later.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_xsk.h`
- Purpose: AF_XDP/XSK public interface plus no-op or error stubs when `CONFIG_XDP_SOCKETS` is disabled.
- Important symbols: `PKTS_PER_BATCH`, pool setup, zero-copy Rx/Tx helpers, wakeup entrypoint, cleanup helpers, buffer reallocation, and q-vector IRQ/NAPI helpers.
- Dependencies: `ice_txrx.h`.
- Integration role: exposes exactly the XSK-specific hooks used by the rest of the driver without forcing AF_XDP dependencies into generic code paths.
- Risks: disabled-config stubs often return success-like values (`0` or `false`), so callers must already branch on feature/config support appropriately.
- Study notes: the header mirrors the main operational split in `ice_xsk.c`: pool lifecycle, Rx/Tx datapath, and interrupt/NAPI plumbing.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.c`
- Purpose: virtchnl opcode allowlisting based on VF lifecycle stage and negotiated capability bits.
- Important symbols: `default_allowlist_opcodes`, `working_allowlist_opcodes`, capability-specific opcode arrays, `ice_vc_set_default_allowlist`, `ice_vc_set_working_allowlist`, `ice_vc_set_caps_allowlist`, and query helper `ice_vc_is_opcode_allowed`.
- Dependencies: `virtchnl` opcodes and VF capability bit definitions, plus the VF bitmap `opcodes_allowlist`.
- Integration role: enforces a least-privilege control plane for PF<->VF messaging. Reset/init code in `ice_vf_lib.c` explicitly resets the allowlist.
- Risks: the `BIT_INDEX(caps)`/`HWEIGHT((caps) - 1)` mapping assumes each capability constant is a single-bit value and that the array size/order stays aligned with capability definitions. A mismatch would silently map capabilities to wrong opcode sets.
- Study notes: there are three phases of permissions: default after VF creation, working after resources are allocated, and cap-gated extras.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/allowlist.h`
- Purpose: declarations for virtchnl opcode allowlist helpers.
- Important symbols: query helper plus setters for default, working, and caps-based allowlists.
- Dependencies: `ice.h` for VF definitions.
- Integration role: tiny policy interface shared by VF reset and virtchnl message-handling code.
- Risks: none in the header itself; correctness depends on consistent capability/opcode tables in the `.c`.
- Study notes: pair this with `ice_initialize_vf_entry` and reset paths to see when the allowlist gets rebuilt.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.c`
- Purpose: VF-facing Flow Director control plane: validate virtchnl FDIR rules, translate them into `ice` flow/profile/filter programming, manage per-VF FDIR control VSI, and complete async add/delete via interrupt/timer context.
- Important symbols: `struct virtchnl_fdir_fltr_conf`; parse/validate helpers `ice_vc_fdir_parse_pattern`, `ice_vc_fdir_parse_action`, `ice_vc_validate_fdir_fltr`; profile management (`ice_vc_fdir_alloc_prof`, `ice_vc_fdir_write_flow_prof`, `ice_vc_fdir_rem_prof`); async context handling (`ice_vc_fdir_set_irq_ctx`, `ice_vc_fdir_irq_handler`, `ice_flush_fdir_ctx`); public entrypoints `ice_vc_add_fdir_fltr`, `ice_vc_del_fdir_fltr`, `ice_vf_fdir_init`, `ice_vf_fdir_exit`.
- Dependencies: VF library/private helpers, parser library for raw/binary FDIR profiles, `ice_flow_*` profile APIs, filter programming helpers, timers, IDR/list management, and virtchnl protocol/action structures.
- Integration role: this is the virtualization-specific FDIR subsystem. It turns VF requests into both software bookkeeping and hardware programming, using a dedicated control VSI for FDIR programming feedback.
- Risks: state management is complex: per-VF rule list, IDR IDs, parser profiles, hardware profiles, async IRQ/timer completion, and counter cleanup all must stay consistent. Add/delete completion is asynchronous and failure recovery is split across timer/IRQ/service-task paths. Several paths allocate with `devm_kzalloc` for objects that are logically per-rule and manually freed, which deserves attention.
- Study notes: separate two modes while reading: normal structured-rule flow and raw/parser-backed flow. Also follow the async lifecycle: queue request -> set `ctx_irq` + timer -> program control VSI -> IRQ or timeout populates `ctx_done` -> service task calls `ice_flush_fdir_ctx`.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/fdir.h`
- Purpose: declarations and small shared types for VF FDIR support.
- Important symbols: `enum ice_fdir_ctx_stat`, `struct ice_vf_fdir_ctx`, `struct ice_vf_fdir`, and public APIs for add/delete/init/exit/IRQ flush handling.
- Dependencies: relies on virtchnl opcodes, timers, descriptors, IDR/list/spinlock types, and `ICE_FLTR_PTYPE_MAX` / `ICE_FD_HW_SEG_MAX` constants from included driver headers.
- Integration role: captures the persistent per-VF FDIR state layout stored inside `struct ice_vf`.
- Risks: `ctx_irq` and `ctx_done` are only guarded by `ctx_lock`; callers must follow the intended ownership transitions closely.
- Study notes: the two-context design is important: one slot tracks the in-flight request, the other carries a completed IRQ/timeout event until the PF service task flushes it.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/queues.c`
- Purpose: virtchnl queue/interrupt/bandwidth/quanta management for VFs, including enabling/disabling queues, queue pair configuration, MSI-X mapping, per-queue shapers, and queue-count requests.
- Important symbols: `ice_vc_ena_qs_msg`, `ice_vc_dis_qs_msg`, `ice_vc_cfg_irq_map_msg`, `ice_vc_cfg_q_bw`, `ice_vc_cfg_q_quanta`, `ice_vc_cfg_qs_msg`, `ice_vc_request_qs_msg`; helpers such as `ice_vc_get_max_frame_size`, `ice_vf_vsi_dis_single_txq`, `ice_vf_cfg_q_quanta_profile`.
- Dependencies: virtchnl queue/IRQ config structs, VSI queue-control helpers, rate-limit and quanta register programming, VF state/bitmap helpers from `ice_vf_lib_private.h`, and LAG coordination around queue reconfiguration.
- Integration role: this is the PF-side implementation of many VF virtchnl operations related to datapath resources. It translates VF-relative queue IDs and bitmaps into VSI/ring operations and hardware programming.
- Risks: validation is extensive but partial rollback is imperfect; `ice_vc_cfg_qs_msg` disables queues in reverse on failure, but only for indices it already iterated. Queue-bandwidth/quanta limits depend on both VF admin limits and shared device resources. Bitmap validation uses a fixed `ICE_MAX_RSS_QS_PER_VF` ceiling; callers must respect that rather than actual dynamic queue counts.
- Study notes: there are three different resource-control layers here: ring configuration, interrupt mapping, and scheduler controls (bandwidth/quanta). Also note that a successful queue-count request does not return a response immediately; it triggers a VF reset so resources can be reallocated.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/queues.h`
- Purpose: declarations for VF virtchnl queue-management handlers.
- Important symbols: max-frame query and handlers for enable/disable/configure IRQ map, bandwidth, quanta, queue pairs, and queue-count requests.
- Dependencies: only `linux/types.h` and forward declaration of `struct ice_vf`.
- Integration role: small interface surface for whatever dispatch layer routes virtchnl queue-related opcodes.
- Risks: none in the header itself.
- Study notes: this header shows the functional decomposition of VF queue control in this driver: queue state, IRQ mapping, scheduler parameters, queue resource count, and max-frame calculation.
