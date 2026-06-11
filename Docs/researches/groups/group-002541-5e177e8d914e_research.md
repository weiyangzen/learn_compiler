## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.h`
- Central shared header for the OcteonTX2/CN10K/CN20K NIC driver stack; defines device IDs, capability bits, mailbox wrappers, register access helpers, queue/flow/PTP/QoS/MACsec state, and the main `struct otx2_nic`.
- Important symbols: `struct otx2_hw`, `struct otx2_nic`, `struct otx2_flow_config`, `struct otx2_ptp`, `struct dev_hw_ops`; flag namespaces in `cap_flag` and `flags`; inline platform probes like `is_dev_otx2()`, `is_dev_cn10kb()`, `is_cn20k`-style helpers.
- Dependencies are broad and intentional: Linux netdev/ethtool/PTP/devlink/DCB/MACsec APIs, RVU/NPC/mbox interfaces, QoS/rep/IPsec/CN20K-specific headers. This header is the contract tying all later `.c` files together.
- Integration role: hides block-address remapping in `otx2_get_regaddr()`, normalizes mailbox send/wait helpers, abstracts CN10K/CN20K free/alloc pointer operations, and publishes most cross-file entry points.
- Risks: very high coupling; bit positions in `cap_flag`/`flags` are ABI-like internal contracts and must stay synchronized across all translation units. `otx2_atomic64_add()` is only real on `CONFIG_ARM64`; non-ARM64 fallback returns `0`, so callers implicitly assume supported architecture. Many inline mailbox helpers may sleep and are unsafe in atomic contexts unless the busy-poll variant is used.
- Study notes: `otx2_setup_dev_hw_settings()` is the main per-silicon capability gate; `otx2_get_smq_idx()` shows how base TX, PFC, and QoS queues resolve to scheduler queues; `MBOX_MESSAGES` macro expansion generates typed mailbox allocators.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dcbnl.c`
- Implements DCBNL-facing Priority Flow Control support: validates PFC bitmap vs queue count, allocates per-priority TX scheduler chains, remaps SQ->SMQ bindings, pushes CGX PFC config, and updates BPIDs in RQ/Aura contexts.
- Important symbols: `otx2_pfc_txschq_alloc[_one]()`, `otx2_pfc_txschq_update()`, `otx2_config_priority_flow_ctrl()`, `otx2_update_bpid_in_rqctx()`, and `otx2_dcbnl_ops`.
- Dependencies: `CONFIG_DCB`, mailbox AQ/NIX/CGX messages, netdev queue stop/start helpers, scheduler APIs declared in `otx2_common.h`.
- Integration role: sits between Linux DCBNL and the hardware scheduler/backpressure model. It is also called indirectly by flow handling when VLAN-priority rules need per-priority BPIDs.
- Risks: `otx2_pfc_update_sq_smq_mapping()` ignores the return value of `otx2_sync_mbox_msg()`, so SQ remap failures can be silent. `queue_to_pfc_map` uses `u8` values with `0` as the implicit “unset” state, which makes priority `0` ambiguous and weakens duplicate-mapping checks.
- Study notes: the code assumes PFC priorities map directly onto queue indices; CN10K uses `nix_cn10k_aq_enq`, older parts use `nix_aq_enq`, with different SMQ mask widths.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.c`
- Exposes driver runtime knobs through devlink and, when enabled, manages devlink eswitch mode for representor-capable devices.
- Important symbols: devlink params `mcam_count` and `unicast_filter_count`; validators `otx2_dl_mcam_count_validate()` / `otx2_dl_ucast_flt_cnt_validate()`; registration via `otx2_register_dl()`.
- Dependencies: devlink core, `struct otx2_flow_config`, MCAM flow init/allocation helpers, and representor APIs under `CONFIG_RVU_ESWITCH`.
- Integration role: gives user space a supported path to resize ntuple MCAM allocation and unicast filter count without directly touching ethtool flow programming.
- Risks: `otx2_dl_mcam_count_set()` ignores the return value/partial-allocation behavior of `otx2_alloc_mcam_entries()`, so user-visible state can drift from requested state. `unicast_filter_count` reinitializes MCAM defaults by deleting and rebuilding flows, which is disruptive even though active-rule validation blocks the common unsafe case.
- Study notes: eswitch mode is PF-only and gated by `otx2_rep_dev(pfvf->pdev)`; mode transitions directly call `rvu_rep_create()` / `rvu_rep_destroy()`.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_devlink.h`
- Minimal header defining the driver-private devlink wrapper `struct otx2_devlink` and the public register/unregister entry points.
- Important symbols: `struct otx2_devlink { struct devlink *dl; struct otx2_nic *pfvf; }`.
- Dependencies: implicit `struct devlink` and `struct otx2_nic` definitions from included users; no standalone logic.
- Integration role: keeps the core NIC object linked to devlink-owned state without embedding devlink internals into `struct otx2_nic`.
- Risks: tiny surface area; correctness depends entirely on lifetime ordering in callers.
- Study notes: this header exists mainly to break include cycles and keep devlink state opaque.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_dmac_flt.c`
- Wraps CGX/RPM mailbox operations for destination-MAC filter management: add, update, remove, and query maximum supported DMAC entries.
- Important symbols: `otx2_dmacflt_add()`, `otx2_dmacflt_remove()`, `otx2_dmacflt_update()`, `otx2_dmacflt_get_max_cnt()`, plus the PF-MAC special paths `*_pfmac()`.
- Dependencies: mailbox message types for MAC add/set/update/del/reset/max-entries; `flow_cfg->bmap_to_dmacindex` supplied by flow init code.
- Integration role: provides the hardware whitelist side of DMAC filtering, while `otx2_flows.c` tracks logical rule ownership and bitmap placement.
- Risks: index bookkeeping is critical; stale `bmap_to_dmacindex[]` values would target the wrong CGX/RPM slot. `otx2_dmacflt_do_remove()` ignores its `mac` argument entirely, so correctness depends solely on saved index state.
- Study notes: PF interface MAC uses “set/reset” semantics instead of generic add/remove; ordinary unicast filters use returned CGX/RPM indices that must be cached for later update/delete.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ethtool.c`
- Implements most PF/VF ethtool surfaces: stats, channels, rings, IRQ coalescing, pause frames, RSS key/indir/hash fields, ntuple flows, FEC, link modes, timestamps, and separate VF op tables.
- Important symbols: `otx2_ethtool_ops`, `otx2vf_ethtool_ops`, RSS helpers (`otx2_get_rss_hash_opts()`, `otx2_set_rxfh()`), ring/channel setters, `otx2_get_fwdata()`, and FEC/link-mode translation helpers.
- Dependencies: ethtool core, CGX firmware mailbox replies, PTP helpers, flow APIs, RSS APIs, and queue-stat update helpers.
- Integration role: user-facing control plane for nearly every runtime NIC knob; it fans into flow management, queue reconfiguration, mailbox-based port settings, and PTP.
- Risks: several getters perform mailbox I/O and can be relatively expensive. `otx2_set_channels()` stops the interface first; if `otx2_set_real_num_queues()` fails, the function returns without reopening the device. RSS getters intentionally skip AF_XDP zero-copy queues, so returned indirection tables can be sparse/stale at those positions.
- Study notes: PF stats include CGX/RPM and FEC counters when supported; VF stats are trimmed. Link-mode translation is done manually from CGX firmware bitmaps to ethtool link-mode masks.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_flows.c`
- Core MCAM/ntuple/VLAN/DMAC flow engine. It allocates MCAM entries, translates ethtool flow specs into `npc_install_flow_req`, tracks installed rules in software, and manages special default entries for unicast/VLAN/VF VLAN behavior.
- Important symbols: `struct otx2_flow`, `otx2_alloc_mcam_entries()`, `otx2_mcam_entry_init()`, `otx2_add_flow()`, `otx2_remove_flow()`, `otx2_enable_rxvlan()`, `otx2_dmacflt_reinstall_flows()`.
- Dependencies: NPC/NIX/NPA mailbox protocols, ethtool flow-spec ABI, `sort()`, DCB hooks for PFC/BPID updates, and DMAC-filter mailbox wrappers.
- Integration role: feeds both ethtool ntuple operations and driver-internal default flow programming; it is also the bridge between software rule locations and hardware MCAM/DMAC resources.
- Risks: `otx2_mcam_pfl_info_get()` caches profile info in a function-static variable shared across all devices, so mixed-profile systems would reuse the first result. DMAC-filter installation paths call `otx2_dmacflt_add()` without checking the return value, so software rule state can diverge from hardware state. PFC cleanup in `otx2_remove_flow()` passes `flow_spec.ring_cookie` back as a queue index, even though ring cookies may encode more than a raw queue number.
- Study notes: CN20K adds keyword-width handling via `otx2_get_kw_type()`. The code supports two parallel rule spaces: MCAM ntuple entries and CGX/RPM DMAC filter slots, with DMAC rules offset after `flow_cfg->max_flows`.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_pf.c`
- Main PF driver implementation: PCI probe/remove, mailbox plumbing with AF and VFs, IRQ registration, queue/NAPI lifecycle, SR-IOV/FLR handling, netdev ops, XDP, VF config, QoS/PFC integration, and hardware resource bring-up/teardown.
- Important symbols: `otx2_probe()`, `otx2_open()`, `otx2_stop()`, `otx2_netdev_ops`, mailbox handlers (`otx2_pfaf_mbox_*`, `otx2_pfvf_mbox_*`), `otx2_init_hw_resources()`, `otx2_select_queue()`, `otx2_xdp_setup()`, `otx2_sriov_enable()/disable()`.
- Dependencies: nearly every helper module in this subset plus PCI/MSI-X, workqueues, NAPI, XDP, IOMMU, PTP, IPsec, QoS, MACsec, devlink, DCB, and representor support.
- Integration role: orchestration layer for the whole driver. It binds hardware resources to Linux netdev semantics and mediates every control/data-plane transition.
- Risks: error handling is complex and stateful. `otx2_ndc_sync()` logs `"NDC sync operation failed"` when `otx2_sync_mbox_msg()` returns `0`, which is inverted. VF mailbox forwarding temporarily aliases mailbox backing memory (`dst_mdev->mbase = src_mdev->mbase`); correctness relies on strict locking and serialized use. XDP/program/queue reconfiguration paths stop and reopen the interface, so reopen failures leave the device down.
- Study notes: open path order matters: allocate queue structs -> init HW/NPA/NIX -> register NAPI/IRQs -> setup RSS/VLAN/PTP/QoS -> enable Rx/Tx -> program rx mode. `otx2_select_queue()` shows the precedence chain: HTB QoS first, then PFC VLAN-priority mapping, then normal stack selection.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.c`
- Implements PTP clock registration and runtime behavior, with two modes: direct hardware time adjustment when AF reports atomic-update support, or a `cyclecounter`/`timecounter` shim otherwise.
- Important symbols: `otx2_ptp_init()`, `otx2_ptp_destroy()`, `otx2_ptp_enable()`, `otx2_ptp_hw_*` vs `otx2_ptp_tc_*`, `ptp_tstmp_read()`, `otx2_sync_tstamp()`, `otx2_ptp_extts_check()`.
- Dependencies: Linux PTP core, timecounter/cyclecounter APIs, mailbox PTP operations, and timestamp conversion helpers from `otx2_ptp.h`.
- Integration role: backs ethtool timestamp info and `ndo_hwtstamp_{get,set}` in the PF driver; also supports external timestamp and periodic output requests via the PHC interface.
- Risks: mailbox locking is inconsistent; some PTP mailbox ops take `mbox.lock`, others do not, so serialization depends on caller context. `otx2_ptp_destroy()` cancels `synctstamp_work` but not `extts_work`, leaving a visible use-after-free risk if external timestamping had been enabled.
- Study notes: `is_tstmp_atomic_update_supported()` is the capability fork. Non-atomic mode uses `timecounter_cyc2time`; atomic mode treats hardware timestamps as already-correct nanoseconds.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.h`
- Small hardware-format adapter header for PTP timestamps plus exported init/query helpers.
- Important symbols: `otx2_ptp_convert_rx_timestamp()`, `otx2_ptp_convert_tx_timestamp()`, `cn10k_ptp_convert_timestamp()`.
- Dependencies: endian helpers and `NSEC_PER_SEC`; consumed by `otx2_ptp.c` and timestamping paths elsewhere.
- Integration role: isolates per-silicon timestamp wire formats so the runtime can choose the right converter during `otx2_ptp_init()`.
- Risks: these are low-level format contracts; any firmware/hardware format change breaks timestamp interpretation immediately. The OTX2 RX helper relies on big-endian reinterpretation of a raw `u64`.
- Study notes: OTX2 uses different RX and TX formats; CN10K/CN20K pack seconds in the upper 32 bits and nanoseconds in the lower 32 bits.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_reg.h`
- Register-map header defining PF/VF, mailbox, NPA, NIX, LMT, and CN20K-specific CSR offsets/macros.
- Important symbols: `RVU_FUNC_BLKADDR_SHIFT/MASK`, PF/VF mailbox register families, `NPA_LF_*`, `NIX_LF_*`, `LMT_LF_*`, and CN20K mailbox indirection registers like `RVU_MBOX_AF_PFX_ADDR`.
- Dependencies: `rvu_struct.h` for block IDs and related hardware constants.
- Integration role: consumed by `otx2_get_regaddr()` and every interrupt/resource-management path; this file is effectively the internal MMIO ABI for the driver.
- Risks: pure macro layer with no type safety; a wrong constant silently targets the wrong hardware block. Mixed-generation namespaces make it easy to use a CN20K register in a legacy path or vice versa.
- Study notes: the register families are organized by hardware function block, not by feature. Understanding `RVU_FUNC_BLKADDR_*` is key to reading the common register-access helpers.
