## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.c`
- Purpose: CN20K-specific AF-side NPC implementation. It programs parser/KPU/KPM state, MKEX extractor profiles, extended MCAM entries, CN20K mailbox handlers, MCAM subbank allocation, virtual-index mapping, default rule management, and defragmentation.
- Important symbols/config: `npc_priv` is the global state bucket for bank/subbank geometry and all xarray maps. `npc_mkex_extr_default` is the built-in MKEX profile. `KEX_EXTR_CFG`, `NPC_DFT_RULE_ID_*`, `NPC_DFT_RULE_PRIO`, and `KPU_OFFSET` encode key hardware conventions. Virtual MCAM indices start at `bank_depth * 2`; real-vs-virtual translation is via `xa_idx2vidx_map`/`xa_vidx2idx_map`.
- Dependencies: heavy use of `rvu_read64`/`rvu_write64`, CN20K register macros from `cn20k/reg.h`, shared mailbox/request structs from `mbox.h`, and parser/profile types from `npc.h` plus other NPC headers. Resource accounting depends on Linux `xarray`, bitmaps, mutexes, and the shared `rvu->hw->mcam` state.
- Integration role: this is the CN20K backend behind AF mailbox operations such as `NPC_CN20K_MCAM_*`, `NPC_MCAM_DEFRAG`, `NPC_MCAM_GET_NUM_KWS`, and default-rule discovery. It also bridges firmware/profile blobs into live hardware state through `npc_cn20k_apply_custom_kpu()` and `npc_cn20k_load_mkex_profile()`.
- Risks: many update paths span hardware programming plus multiple software maps; several error paths admit partial rollback only, and defrag explicitly treats some failures as non-recoverable. `npc_priv` is static/global, so lifetime and multi-device assumptions matter. Lock ordering is subtle (`mcam->lock`, per-subbank locks, `npc_priv.lock`), and correctness depends on consistent MCAM key-type/subbank geometry.
- Study notes: the core mental model is “two physical banks, multiple logical subbanks, X2/X4 key-width sections, optional virtual indices for movable entries.” Read in this order: MCAM entry read/write helpers, subbank alloc/free path, vidx maps, then defrag/default-rule code.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.h`
- Purpose: CN20K NPC public header. It defines subbank/resource metadata, MKEX/KPU firmware layout, CN20K parse-nibble constants, and the function surface exported by `npc.c`.
- Important symbols/config: `MKEX_CN20K_SIGN`, `MKEX_END_SIGN`, `MAX_NUM_BANKS`, `MAX_NUM_SUB_BANKS`, `MAX_SUBBANK_DEPTH`, `enum npc_dft_rule_id`, `struct npc_subbank`, `struct npc_priv_t`, `struct npc_mcam_kex_extr`, and `struct npc_cn20k_kpu_profile_fwdata`. `NPC_CN20K_PARSE_NIBBLE_*` and `NPC_CN20K_PARSE_NIBBLE_INTF_{RX,TX}` define the default parse-key composition.
- Dependencies: relies on shared NPC constants such as `MKEX_NAME_LEN`, `NPC_MAX_INTF`, `NPC_MAX_LT`, `struct cn20k_mcam_entry`, `struct npc_kpu_profile_adapter`, and `struct npc_lt_def_cfg` from other headers in the driver.
- Integration role: this header is the contract between CN20K NPC internals and the rest of the AF code. The packed MKEX/KPU structures are also firmware/blob-facing ABI definitions.
- Risks: hardware-facing bitfield and packed structures are layout-sensitive. `CN20K_SET_EXTR_LT` is defined twice identically, which is harmless but noisy and easy to miss during maintenance. `npc_priv_t.num_banks` is `const`, so initialization assumptions are fixed at compile time.
- Study notes: treat `struct npc_mcam_kex_extr` and `struct npc_cn20k_kpu_profile_fwdata` as binary formats, not just in-memory helpers.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/reg.h`
- Purpose: CN20K register-address header for RVU mailbox and NPC extended CSRs.
- Important symbols/config: `RVU_MBOX_*` offsets for CN20K mailbox triggering, `NPC_AF_KPMX_*`/`NPC_AF_KPUX_*` programming addresses, `NPC_AF_MCAM_SECTIONX_CFG_EXT`, and the extended MCAM register builders `NPC_AF_CN20K_MCAMEX_BANKX_*_EXT`.
- Dependencies: includes shared `rvu.h`/`rvu_reg.h`; consumers are primarily `cn20k/npc.c` and `af/mbox.c`.
- Integration role: this file is the address-calculation layer that lets generic AF code program CN20K-specific hardware layouts without hardcoding raw numbers in logic paths.
- Risks: register macros are ABI-critical; any offset mistake directly misprograms hardware. `RVU_MBOX_AF_VFAF_INT_ENA_W1C` is defined twice. Several macros use statement expressions and shift/or math, so call sites assume parameters are side-effect free.
- Study notes: the `_EXT` MCAM registers are the key distinction from older chips; they underpin CN20K’s wider-key and per-bank extended MCAM handling.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/struct.h`
- Purpose: CN20K hardware context layout definitions for NIX/NPA plus interrupt-vector enums.
- Important symbols/config: `enum rvu_mbox_pf_int_vec_e`, `enum rvu_af_cn20k_int_vec_e`, and the 128-byte context structs `nix_cn20k_sq_ctx_s`, `nix_cn20k_cq_ctx_s`, `nix_cn20k_rq_ctx_s`, `npa_cn20k_aura_s`, `npa_cn20k_pool_s`.
- Dependencies: these types are consumed by CN20K mailbox AQ request/response structs in `mbox.h`.
- Integration role: they define the exact software view of AQ-programmable hardware contexts, so AF mailbox handlers can read/write CN20K contexts without chip-specific casting elsewhere.
- Risks: these are bitfield-heavy hardware ABI structures; compiler layout and endianness must match expectations. The `static_assert` after `struct nix_cn20k_cq_ctx_s` mistakenly checks `sizeof(struct nix_cn20k_sq_ctx_s)` again, so CQ size is not actually asserted there.
- Study notes: the `W0`/`W1` comments are useful anchors when cross-referencing AQ register manuals or debugging context dumps.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/common.h`
- Purpose: shared AF utility header with queue-memory helpers, queue sizing macros, NIX/NPA constants, link/channel numbering, scheduler enums, and common action encodings.
- Important symbols/config: `struct qmem`, `qmem_alloc()`, `qmem_free()`, `struct admin_queue`, `Q_SIZE_*`, `AQ_SIZE`, `NIX_RX_ACTIONOP_*`, `NIX_TX_ACTIONOP_*`, `NIX_INTF_{RX,TX}`, `NIX_LINK_*`, `NIX_CHAN_*`, and RSS/channel limits.
- Dependencies: includes `rvu_struct.h`; many mailbox and datapath headers depend on these constants.
- Integration role: this is the cross-cutting vocabulary layer shared by mailbox payloads, AQ management, and NPC/NIX/NPA code.
- Risks: `qmem_alloc()` adjusts `base`/`iova` for alignment after DMA allocation, so callers must pair it with `qmem_free()` exactly. Many macros assume power-of-two sizing and correct queue-type inputs.
- Study notes: `NIX_INTF_RX`/`NIX_INTF_TX` and channel/link macros are directly relevant when reading NPC rule installation and default steering behavior.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/lmac_common.h`
- Purpose: common CGX/RPM MAC abstraction layer for AF code.
- Important symbols/config: `struct lmac` holds per-port command/link/filter state; `struct mac_ops` is the hardware-variant vtable; `struct cgx` is the top-level MAC block object. Exported helpers are `cgx_write()`, `cgx_read()`, `lmac_pdata()`, `cgx_fwi_cmd_send()`, `cgx_fwi_cmd_generic()`, `is_lmac_valid()`, and `rpm_get_mac_ops()`.
- Dependencies: includes `rvu.h` and `cgx.h`; uses shared types like `struct cgx_link_user_info`, `struct cgx_event_cb`, and bitmap/resource helpers.
- Integration role: AF mailbox and link-management paths can target either CGX or RPM via one interface, with register offsets, interrupt model, stats counts, and control operations selected through `mac_ops`.
- Risks: concurrency is spread across `cmd_lock`, `event_cb_lock`, and `cgx->lock`; this header documents the locks but does not enforce ordering. Function-pointer completeness is critical because MAC-family behavior is dispatched indirectly.
- Study notes: the comments explain the main CGX vs RPM differences: CSR offsets, interrupt source, LMAC numbering, stats layout, and lane topology.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.c`
- Purpose: mailbox transport implementation for AF/PF/VF communication, with a CN20K-specific setup path for trigger registers.
- Important symbols/config: `msgs_offset`, `cn20k_mbox_setup()`, `otx2_mbox_setup()`, `otx2_mbox_init()`, `otx2_mbox_regions_init()`, `otx2_mbox_msg_send_data()`, `otx2_mbox_wait_for_rsp()`, `otx2_mbox_alloc_msg_rsp()`, `otx2_mbox_get_rsp()`, and `otx2_mbox_check_rsp_msgs()`.
- Dependencies: `mbox.h` provides layout and message types; `cn20k/reg.h` supplies CN20K trigger offsets; `is_cn20k()` gates the setup variant; tracepoints instrument send/wait/check paths.
- Integration role: everything above AF hardware programming depends on this shared control-plane transport. CN20K support here is mostly trigger/register selection; the message buffer format stays common.
- Risks: response handling is polling-based with fixed timeouts. Correctness depends on ordering around shared memory writes (`smp_wmb()` before trigger). Bounce-buffer mode copies only payload/body into hardware mailboxes before signaling, so header accounting must stay consistent.
- Study notes: understand the two orthogonal axes: direction (`AFPF`, `PFAF`, `PFVF`, `VFPF`) and channel (`DOWN` vs `UP`). CN20K differs mainly in trigger CSR encoding and shift widths.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/mbox.h`
- Purpose: mailbox protocol definition header. It defines mailbox memory layout, transport structs, message IDs, and the request/response structs for AF/PF/VF control operations.
- Important symbols/config: `MBOX_SIZE`, region offsets/sizes, `MBOX_DIR_*`, `struct otx2_mbox`, `struct otx2_mbox_dev`, `struct mbox_hdr`, `struct mbox_msghdr`, the `MBOX_MESSAGES`/`MBOX_UP_*` ID tables, and the large family of payload structs. For CN20K specifically: `cn20k_mcam_entry`, `npc_cn20k_mcam_write_entry_req`, `npc_cn20k_mcam_alloc_and_write_entry_req`, `npc_cn20k_mcam_read_entry_rsp`, `npc_cn20k_get_kex_cfg_rsp`, `npa_cn20k_aq_enq_*`, and `nix_cn20k_aq_enq_*`.
- Dependencies: includes `common.h`, `cn20k/struct.h`, and `rvu_struct.h`; `mbox.c` implements the transport using these definitions, and `npc.c` implements several CN20K NPC handlers.
- Integration role: this is the AF/PF/VF ABI surface. The message list binds numeric IDs to specific structs and is the source of truth for what remote control operations exist.
- Risks: ID values and struct layouts are compatibility-sensitive. Several structs intentionally reserve space for forward expansion; callers must not assume padding is meaningless. `MKEX_NAME_LEN` is redefined within multiple response-struct blocks, which works but increases macro-scope fragility.
- Study notes: for this subset, the CN20K additions show the architectural delta clearly: wider MCAM entries, virtual-index aware allocation, CN20K AQ context types, defrag support, and profile/KEX introspection over mailbox.
