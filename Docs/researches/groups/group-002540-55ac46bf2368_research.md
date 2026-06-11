## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.h`
- Purpose: central register/bitfield map for the RVU AF driver and related hardware blocks (RVU, NPA, NIX, SSO, SSOW, TIM, CPT, NPC, NDC, LBK, APR). It is the low-level ABI that other AF/NIC code uses to compute MMIO offsets.
- Important symbols: large families of offset macros such as `RVU_AF_*`, `NIX_AF_*`, `NPA_AF_*`, `CPT_AF_*`, plus masks like `NIX_AF_LINKX_BASE_MASK`, `NIX_VLAN_ETYPE_MASK`, `APR_LMT_MAP_ENT_*`. Many macros encode indexed register banks by shifting `a/b/c` parameters into block-local address layouts.
- Dependencies: expects Linux bit helpers like `BIT_ULL()`/`GENMASK_ULL()` and integer types like `u64`/`uint64_t` to be visible through includers. Some macros are used directly by `rvu_rep.c`, `rvu_switch.c`, `rvu_sdp.c`, and NIC-side CN10K/CN20K code.
- Integration role: this header is the common contract between mailbox/resource-management logic and actual hardware programming. The queue/context structs in `rvu_struct.h` match many of the admin queue and stats registers defined here.
- Risks: several macros in the prompt look malformed, e.g. `RVU_AF_PFX_BAR4_CFG`, `RVU_AF_PFX_VF_BAR4_ADDR`, `RVU_AF_PFX_VF_BAR4_CFG`, `RVU_AF_PFX_LMTLINE_ADDR` reference `a` without declaring a macro parameter. NPC `NPC_AF_MCAMEX_*` statement-expression macros also hard-code use of a local `rvu` symbol, which tightly couples call sites and makes misuse easy.
- Study notes: read by hardware block family, not top-to-bottom. The naming patterns are consistent: `*_W1S`/`*_W1C` are write-one-set/clear registers; `LFX_*`/`TLx_*`/`MDQX_*` indicate per-LF or per-scheduler-node spaces.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_rep.c`
- Purpose: AF-side representor support for RVU eswitch mode. It builds representor-specific mailbox messages, installs VLAN-based MCAM steering rules, relays representor events upward, and exposes representor stats/state handlers.
- Important symbols: `rvu_rep_up_notify()` sends `rep_event` notifications over AF→PF “up” mailbox; `rvu_mbox_handler_rep_event_notify()` queues incoming rep events into `rep_evtq`; `rvu_rep_install_rx_rule()`/`rvu_rep_install_tx_rule()` program VLAN-tag-based NPC rules; `rvu_rep_install_mcam_rules()` walks CGX-mapped PFs/VFs and allocates two RX + two TX rules per endpoint.
- Dependencies: strong coupling to AF mailbox helpers (`otx2_mbox_alloc_msg_*`, `otx2_mbox_msg_send_up`, `otx2_mbox_wait_for_rsp`), PF/VF lookup helpers (`rvu_get_pfvf`, `rvu_get_pf`, `rvu_make_pcifunc`), NIX/NPC mailbox handlers, and register/mask definitions from `rvu_reg.h`/`rvu_struct.h`.
- Integration role: this is the AF-side rule/control plane for representor mode. `rvu_switch.c` chooses between classic LBK switching and this representor path based on `rvu->rep_mode`.
- Risks: `rvu_rep_get_vlan_id()` returns `0` for both “not found” and the first representor, so missing mappings collapse onto VLAN 0. `rvu_rep_rx_vlan_cfg()` return value is ignored inside `rvu_rep_install_rx_rule()`. `rvu_rep_wq_handler()` ignores failures from `rvu_rep_up_notify()`. Workqueue allocation happens here, but teardown is not visible in this subset and must exist elsewhere to avoid leaks.
- Study notes: the `rte` boolean flips traffic direction. One pass steers traffic from representee to representor using a tagged LBK path; the other pass restores traffic back to the actual PF/VF by matching the same tag.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_sdp.c`
- Purpose: AF-side detection and bookkeeping for SDP PFs/VFs and their programmable channel information.
- Important symbols: `is_sdp_pfvf()`, `is_sdp_pf()`, `is_sdp_vf()` classify PCI functions; `rvu_sdp_init()` discovers SDP PFs either from firmware channel data or by scanning PCI devices with `PCI_DEVID_OTX2_SDP_PF`; mailbox handlers `rvu_mbox_handler_set_sdp_chan_info()` and `rvu_mbox_handler_get_sdp_chan_info()` exchange SDP channel metadata.
- Dependencies: PCI core APIs (`pci_get_device`, `pci_dev_put`), AF helpers (`rvu_get_pf`, `rvu_get_pfvf`, `rvu_get_blkaddr`, `rvu_read64`), and NIX register constants (`NIX_AF_CONST1`).
- Integration role: bridges board/firmware SDP discovery to PF/VF state so other AF/NIC code can treat SDP functions specially and know their channel ranges.
- Risks: `sdp_pf_num[]` is a static global shared across all `rvu` instances, so multi-device behavior depends on external discipline. The bus-number-to-PF mapping (`pdev->bus->number - 1`) is a hardware/platform assumption. `rvu_mbox_handler_set_sdp_chan_info()` assumes `pfvf->sdp_info` is already allocated.
- Study notes: the programmable-channel path uses AF hardware capability state (`hw->cap.programmable_chans`) and falls back to legacy fixed constants when unsupported.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_struct.h`
- Purpose: shared hardware/firmware ABI definitions for RVU AF: block IDs, interrupt vector enums, admin queue opcodes/completion codes, and packed queue/context layouts for NPA/NIX.
- Important symbols: block enums (`enum rvu_block_addr_e`, `enum rvu_block_type_e`), admin queue enums (`npa_aq_*`, `nix_aq_*`), context structs like `npa_aura_s`, `npa_pool_s`, `nix_cq_ctx_s`, `nix_rq_ctx_s`, `nix_sq_ctx_s`, CN10K-specific `nix_cn10k_rq_ctx_s`/`nix_cn10k_sq_ctx_s`, plus stats/vtag enums used by mailbox handlers.
- Dependencies: raw `u64` bitfields and `static_assert()` on `NIX_MAX_CTX_SIZE`. Code elsewhere must use exactly these layouts when building AQ messages or interpreting context dumps.
- Integration role: this header is the semantic companion to `rvu_reg.h`. Mailbox/admin-queue code on both AF and NIC sides populates these structs to match hardware context RAM formats.
- Risks: bitfield layout is compiler- and ABI-sensitive; kernel builds are consistent, but this is still fragile by design. The structs assume exact 128-byte hardware context sizes and will break if a future silicon revision changes them without adding new variants.
- Study notes: separate legacy vs CN10K context structs matter. Newer silicon adds policing/bandwidth-profile fields in RQ and changes SQ scheduler fields (`smq_rr_weight` vs `smq_rr_quantum`).

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_switch.c`
- Purpose: AF-side default eswitch/LBK switching path for CGX-mapped PFs/VFs when representor mode is off.
- Important symbols: `rvu_switch_enable_lbk_link()` programs TL2 so TX MCAM rules can forward to the loopback channel; `rvu_switch_install_rx_rule()` rewrites default unicast RX rules to ignore channel; `rvu_switch_install_tx_rule()` adds DMAC-based TX-to-LBK rules; `rvu_switch_enable()` allocates MCAM entries and chooses between classic switch rules vs representor rules.
- Dependencies: AF/NIX/NPC helpers from `rvu.h`, especially `rvu_get_pfvf`, `rvu_get_nix_blkaddr`, `rvu_mbox_handler_npc_install_flow`, `rvu_nix_tx_tl2_cfg`, and resource alloc/free mailbox handlers.
- Integration role: owns AF-managed LBK-based forwarding between wire-facing PFs/VFs. `rvu_switch_update_rules()` is called later when a PF/VF becomes initialized and needs its deferred rules reinstalled.
- Risks: RX rule installation silently skips uninitialized PF/VFs, relying on later `rvu_switch_update_rules()` to recover. `rvu_switch_update_rules()` ignores return codes from reinstall helpers. Failure cleanup is centralized in `rvu_switch_enable()`, but inner helpers do not do local rollback.
- Study notes: unlike representor mode, this path mostly reuses AF-installed default RX unicast rules and adds one explicit TX MCAM rule per PF/VF.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.c`
- Purpose: tracepoint instantiation unit for RVU AF mailbox/parse tracing.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `rvu_trace.h`, plus exported tracepoint symbols `otx2_msg_alloc`, `otx2_msg_interrupt`, `otx2_msg_process`, `otx2_msg_status`, `otx2_parse_dump`.
- Dependencies: depends entirely on `rvu_trace.h` trace event definitions and Linux tracepoint infrastructure.
- Integration role: provides the single compilation unit that materializes the trace events so other objects can call `trace_otx2_*`.
- Risks: none in logic; this file only wires build-time trace generation.
- Study notes: the exported symbols imply other modules may attach to these tracepoints, not just this driver.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_trace.h`
- Purpose: tracepoint schema for mailbox allocation/send/check/process/wait/status and parse-dump debugging.
- Important symbols: `TRACE_EVENT()` definitions for `otx2_msg_alloc`, `otx2_msg_send`, `otx2_msg_check`, `otx2_msg_interrupt`, `otx2_msg_process`, `otx2_msg_wait_rsp`, `otx2_msg_status`, `otx2_parse_dump`.
- Dependencies: Linux tracepoint macros, PCI naming (`pci_name()`), and mailbox ID decoding via `otx2_mbox_id2name()` from `mbox.h`.
- Integration role: gives both AF and NIC code lightweight observability hooks around the shared mailbox protocol and NIX parse state dumps.
- Risks: some format strings use `%lld` for `u64` fields, which is common in kernel tracepoints but semantically signed. `otx2_parse_dump` accepts mutable `char *msg` though it is only printed.
- Study notes: the header uses the standard kernel trace include pattern (`TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, `define_trace.h`). Consumers call generated `trace_otx2_*` helpers.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/Makefile`
- Purpose: build wiring for the NIC-side Marvell RVU drivers.
- Important symbols/configuration: `CONFIG_OCTEONTX2_PF` builds `rvu_nicpf.o` + `otx2_ptp.o`; `CONFIG_OCTEONTX2_VF` builds `rvu_nicvf.o` + `otx2_ptp.o`; `CONFIG_RVU_ESWITCH` adds `rvu_rep.o`. Optional objects are gated by `CONFIG_DCB`, `CONFIG_MACSEC`, and `CONFIG_XFRM_OFFLOAD`.
- Dependencies: adds `ccflags-y += -I$(srctree)/drivers/net/ethernet/marvell/octeontx2/af`, so NIC code directly includes AF headers.
- Integration role: shows that representor support on the NIC side (`rvu_rep.o`, built from `rep.o`) is feature-gated separately from AF logic, while MACsec/IPsec are optional CN10K add-ons.
- Risks: AF include-path coupling means NIC and AF headers must stay in sync; this is practical but tight.
- Study notes: `cn10k.c`, `cn20k.c`, `cn10k_macsec.c`, and `cn10k_ipsec.c` are PF-only features in this build graph.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.c`
- Purpose: CN10K-specific NIC hardware operations, especially LMTST-based SQ flushing and ingress policer/bandwidth-profile support.
- Important symbols: `otx2_init_hw_ops()` selects legacy vs CN10K ops based on `CN10K_LMTST`; `cn10k_lmtst_init()` allocates per-CPU LMT regions; `cn10k_sq_aq_init()` fills CN10K SQ context fields; `cn10k_sqe_flush()` uses LMTST instead of legacy stores; `cn10k_*ipolicer*()` alloc/free/map/configure ingress policer profiles.
- Dependencies: mailbox alloc/sync helpers, per-CPU allocation, `qmem_alloc`, hardware structs from `otx2_struct.h`, and shared abstractions in `struct dev_hw_ops`.
- Integration role: plugs CN10K-specific behavior under the generic NIC driver. `otx2_common.c` calls through `pfvf->hw_ops`, while TC/policer features rely on the CN10K-only `NIX_AQ_CTYPE_BANDPROF` path.
- Risks: rate/burst programming is integer-approximation code with capped exponents; edge rates are quantized. `cn10k_free_matchall_ipolicer()` continues unmapping even after per-RQ errors. The code assumes `hw.lmt_info` and dynamic LMT memory were initialized before any flush path is used.
- Study notes: the policing path writes `band_prof_id` low bits plus `band_prof_id_h` high bits, matching the extra profile-space support visible in `rvu_struct.h`.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k.h`
- Purpose: public CN10K NIC header exposing hardware-op prototypes and a small scheduler helper.
- Important symbols: `mtu_to_dwrr_weight()` converts MTU to scheduler quantum using `pfvf->hw.dwrr_mtu`; prototypes cover LMTST init, SQ AQ init, pool refill, policer allocation/config, and hardware-op selection.
- Dependencies: `otx2_common.h` for `struct otx2_nic`, queue types, and capability bits.
- Integration role: lightweight interface layer between generic NIC code and CN10K/CN20K implementations.
- Risks: `mtu_to_dwrr_weight()` assumes `hw.dwrr_mtu` is nonzero; callers rely on earlier AF setup to guarantee that.
- Study notes: CN20K reuses multiple CN10K implementations (`cn10k_sqe_flush`, refill path, policer helpers), so this header effectively serves both generations.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.c`
- Purpose: outbound IPsec XFRM offload for CN10K-class devices using a CPT LF plus NIX/CPT shared scatter-gather handling.
- Important symbols: CPT lifecycle helpers (`cn10k_outb_cptlf_attach/alloc/config/init/clean`), SA programming (`cn10k_outb_prepare_sa()`, `cn10k_outb_write_sa()`), XFRM hooks (`cn10k_ipsec_add_state`, `cn10k_ipsec_del_state`), transmit fast path (`cn10k_ipsec_transmit()`), and SG builder `otx2_sqe_add_sg_ipsec()`.
- Dependencies: Linux XFRM/offload APIs, mailbox resource attach/CPT alloc messages, CN10K LMT flush path, DMA-coherent queues, and `cn10k_ipsec.h` raw CPT/IPsec structs.
- Integration role: optional PF feature behind `CONFIG_XFRM_OFFLOAD`. It allocates one outbound CPT LF, exposes `NETIF_F_HW_ESP`, stores per-SA contexts in `qmem`, and emits CPT instructions alongside normal NIX SQEs.
- Risks: only outbound ESP AES-GCM with `seqiv` is supported; inbound offload is explicitly unsupported. `cn10k_outb_cptlf_iq_disable()` appears to read both `nq_ptr` and `dq_ptr` using `CPT_LF_Q_GRP_PTR_DQ_PTR`, which looks like a visible bug. The CPT availability state machine is spin/poll based (`mdelay`, `usleep_range`, timeout loops). `otx2_dma_map_skb_frag()` may unshare an XFRM skb internally, which makes SG ownership subtle for callers that still retain the old `skb` pointer.
- Study notes: the transmit path packs CPT SG immediately before the NIX SQE so one DMA region can satisfy both engines. The SA write path endian-swaps the SA image before issuing the `WRITE_SA` CPT opcode.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.h`
- Purpose: raw CN10K IPsec/CPT ABI header for the NIC driver.
- Important symbols: queue sizing constants (`CN10K_CPT_INST_*`), CPT LF register encodings (`CN10K_CPT_LF_*`), SA format `struct cn10k_tx_sa_s`, CPT instruction/result structs (`cpt_inst_s`, `cpt_res_s`, `cpt_sg_s`), hardware-state enum, and `struct cn10k_ipsec` per-device state.
- Dependencies: Linux types, `RVU_FUNC_BLKADDR_SHIFT`/`BLKTYPE_CPT` from included NIC headers, and `CONFIG_XFRM_OFFLOAD` for real vs stubbed APIs.
- Integration role: shared contract between `cn10k_ipsec.c` and the rest of the NIC driver for CPT instruction building, SA layout, and feature gating.
- Risks: like `rvu_struct.h`, it relies on exact bitfield packing. The register/mask naming is raw and silicon-specific; misuse is easy outside the intended helper functions.
- Study notes: the `#ifdef CONFIG_XFRM_OFFLOAD` block makes the rest of the driver compile away all IPsec work cleanly when the feature is disabled.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_macsec.c`
- Purpose: CN10K MACsec hardware offload implementation using AF mailbox-managed MCS resources.
- Important symbols: resource allocation/free helpers (`cn10k_mcs_alloc_rsrc`, `cn10k_mcs_free_rsrc`), TX/RX SecY/SC/SA programming (`cn10k_mcs_write_*`), software↔hardware object lookup helpers (`cn10k_mcs_get_txsc`, `cn10k_mcs_get_rxsc`), MACsec netdev ops table `cn10k_mcs_ops`, event handler `cn10k_handle_mcs_event()`, and init/free entry points.
- Dependencies: kernel MACsec APIs (`struct macsec_context`, `macsec_ops`, `macsec_pn_wrapped`), AES ECB helper usage for key hashing, and a large set of MCS mailbox message types from shared NIC headers.
- Integration role: PF-only optional feature behind `CONFIG_MACSEC`. It mirrors Linux MACsec objects into hardware resources: one TX flow/SecY/SC set per SecY plus RX SC/SA objects, then keeps hardware stats synchronized back into software counters.
- Risks: many higher-level configuration helpers chain several mailbox writes and ignore intermediate failures, so partial programming can occur. `cn10k_mcs_init()` logs an error on interrupt-config failure but still returns `0`, hiding initialization failure. Stats handling depends on snapshots and counter clears because some hardware counters are shared across policies.
- Study notes: TX flow matching is by source MAC, RX flow matching is by destination MAC + EtherType + SCI CAM. XPN wrap interrupt handling searches software lists to translate expired hardware SA IDs back to Linux MACsec SAs.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.c`
- Purpose: CN20K-specific NIC support: mailbox interrupt handling, PF↔VF mailbox fan-out, TC MCAM entry management, and CN20K-specific AQ programming for NPA/NIX.
- Important symbols: interrupt handlers `cn20k_pfaf_mbox_intr_handler()`, `cn20k_vfaf_mbox_intr_handler()`, `cn20k_pfvf_mbox_intr_handler()`; IRQ registration/enable/disable helpers; TC entry reorder helpers `cn20k_tc_update_mcam_table_add_req()` / `_del_req()` / `cn20k_tc_alloc_entry()`; CN20K AQ initializers `cn20k_aura_aq_init()`, `cn20k_pool_aq_init()`, `cn20k_sq_aq_init()`; `cn20k_init()` installs the `dev_hw_ops`.
- Dependencies: reuses many CN10K helpers (`cn10k_sqe_flush`, `cn10k_refill_pool_ptrs`, `cn10k_aura_freeptr`) plus generic mailbox and TC flow-list helpers from the rest of the NIC stack.
- Integration role: this file is the main silicon-variant override layer for CN20K. It changes interrupt topology, admin queue message types (`*_cn20k_aq_enq_req`), and TC MCAM allocation behavior.
- Risks: TC entry shifting only works when the earlier portion of the flow list uses the same MCAM keyword width (`kw_type`); mixed X2/X4 flows force allocation failure or special delete behavior. Reordering deletes and reinstalls entries incrementally, so a mid-sequence failure can leave software/hardware state diverged. IRQ teardown assumes the corresponding registration path populated `hw->pfvf_irq_devid`.
- Study notes: the CN20K pool init path creates page pools with fragment-aware sizing (`ALIGN(..., PAGE_SIZE)`), which differs from older silicon and matches the changed CN20K AQ formats.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn20k.h`
- Purpose: public CN20K NIC header for silicon-specific init, mailbox IRQ, and TC MCAM management.
- Important symbols: prototypes for `cn20k_init()`, PFVF mailbox IRQ registration/control, and TC helper entry points for add/delete/alloc/free.
- Dependencies: `otx2_common.h` plus forward declarations of `struct otx2_flow_config` and `struct otx2_tc_flow`.
- Integration role: keeps CN20K-specific hooks visible to the generic NIC driver without exposing implementation detail.
- Risks: minimal; this is an interface header only.
- Study notes: the TC helpers are the main functional delta surfaced here, reflecting CN20K-specific MCAM layout constraints.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.c`
- Purpose: shared NIC core for PF/VF drivers. It handles mailbox-driven hardware setup, stats, MAC/MTU config, RSS/LSO setup, NPA/NIX queue/pool creation, TX scheduling, backpressure, DMA buffer management, and common mailbox response handlers.
- Important symbols: hardware config paths (`otx2_attach_npa_nix`, `otx2_config_npa`, `otx2_config_nix`, `otx2_config_nix_queues`), queue/aura/pool init (`otx2_rq_init`, `otx2_sq_init`, `otx2_cq_init`, `otx2_aura_*`, `otx2_pool_*`), RSS/LSO (`otx2_rss_init`, `otx2_set_flowkey_cfg`, `otx2_setup_segmentation`), scheduler config (`otx2_txsch_alloc`, `otx2_txschq_config`), stats/MAC helpers, and XFRM-aware DMA mapping (`otx2_dma_map_skb_frag`, `otx2_dma_unmap_skb_frags`).
- Dependencies: broad coupling to AF mailbox protocol, PCI/MSI-X, page_pool/XDP/XSK, XFRM, DCB/PFC, and silicon-specific ops via `pfvf->hw_ops`.
- Integration role: this is the central implementation layer shared by `otx2_pf.o`, `otx2_vf.o`, CN10K/CN20K specializations, and optional IPsec/MACsec/XDP features.
- Risks: the file mixes many responsibilities and many init paths allocate several resources before returning on failure, so cleanup correctness depends on external callers. `otx2_dma_map_skb_frag()` can call `skb_unshare()` for XFRM traffic without returning the possibly new `skb` to the caller, which is a visible ownership hazard. `sq->sqe_size = NIX_SQESZ_W16 ? 64 : 128;` is constant-conditioned in the prompt, not runtime-conditioned, which looks suspicious. Feature behavior is heavily shaped by compile-time options (`CONFIG_DCB`, AF_XDP, XFRM).
- Study notes: the `hw_ops` indirection is the key architectural seam. Read this file alongside `cn10k.c` and `cn20k.c` to see which behaviors are generic and which are silicon-specific overrides.
