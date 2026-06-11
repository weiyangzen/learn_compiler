# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_nix.c

Source group: `group-002538-125acbe8372a`
Grouped report: `Docs/researches/groups/group-002538-125acbe8372a_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_nix.c`

- Purpose: AF-side control plane for NIX blocks in Marvell OcteonTX2/CN10K-class hardware. It owns NIX LF lifecycle, AQ transactions, scheduler queues, multicast replication, VLAN tag defs, RSS flowkey algorithms, backpressure IDs, link/FRS config, LSO formats, inline IPsec hooks, and ingress policer/bandwidth-profile management.
- Important symbols/configuration:
  - Block/LF helpers: `rvu_get_next_nix_blkaddr`, `nix_get_nixlf`, `nix_get_struct_ptrs`, `get_nix_hw`.
  - AQ path: `nix_aq_enqueue_wait`, `rvu_nix_blk_aq_enq_inst`, `rvu_nix_aq_enq_inst`, `rvu_nix_verify_aq_ctx`; CQ writes have retry logic for a documented erratum.
  - LF lifecycle: `rvu_mbox_handler_nix_lf_alloc`, `rvu_mbox_handler_nix_lf_free`, `rvu_nix_lf_teardown`, `nix_ctx_free`, `nixlf_rss_ctx_init`.
  - Interface setup: `nix_interface_init/deinit` handles `NIX_INTF_TYPE_CGX`, `LBK`, `SDP`; installs unicast/broadcast/promisc/allmulti NPC entries and multicast replication state.
  - TX scheduling: `nix_setup_txschq`, `rvu_mbox_handler_nix_txsch_alloc/free/cfg`, `nix_reset_tx_*`, `nix_smq_flush`; ownership tracked in `txsch->pfvf_map`.
  - Multicast/MCE: `nix_setup_mcast`, `nix_setup_mce_tables`, `nix_update_mce_rule`, group APIs `rvu_mbox_handler_nix_mcast_grp_*`; ingress uses AQ MCE contexts, egress writes `NIX_AF_TX_MCASTX`.
  - RSS/flow hashing: `set_flowkey_fields`, `reserve_flowkey_alg_idx`, `rvu_mbox_handler_nix_rss_flowkey_cfg`; algorithm storage is limited by `NIX_FLOW_KEY_ALG_MAX`.
  - Traffic control/policers: `nix_setup_ipolicers`, `rvu_mbox_handler_nix_bandprof_*`, `rvu_nix_setup_ratelimit_aggr`; layer encoded in profile `qidx`.
  - Hardware feature gating is pervasive through `rvu->hw->cap` and silicon checks like `is_rvu_otx2`, `is_cn20k`.
- Dependencies/integration:
  - Heavy use of RVU core helpers and register I/O: `rvu_read64/write64`, `rvu_poll_reg`, `rvu_lf_reset`, resource bitmaps, `qmem_alloc/free`, mailbox request/response structs.
  - NPC/CGX/CPT/MCS integration is central: MAC/pkind setup, MCAM flow install/enable/disable, PTP setup, inline IPsec CPT queue/credit programming, multicast replay pkind allocation.
  - This file is the AF endpoint for many mailbox handlers exposed to PF/VF drivers.
- Risks / sharp edges:
  - Large amount of silicon-variant branching; behavior differs across OTX2/CN10K/CN20K and capability bits.
  - Resource ownership is encoded in software maps (`pfvf_map`, `entry2pfvf_map`, `fn_map`, `match_id`) plus locks; teardown bugs can leak schedulers/BPIDs/profiles.
  - Several errata workarounds exist (`SW_SYNC` twice, CQ AQ retry, shaper toggle sequencing, NDC cacheline unlock), implying fragile hardware interactions.
  - Multicast group update paths reallocate contiguous MCE spans; failure handling is nontrivial and easy to regress.
  - AQ code manipulates raw context blobs and masks, so struct-layout/ABI changes are high risk.
- Study notes:
  - Read in layers: LF allocation/AQ first, then TX scheduler ownership/flush, then multicast/MCE, then policers/IPsec.
  - The file’s main design pattern is “software ownership map + mailbox handler + hardware register/context programming”.
  - Pay attention to comments: many encode hardware semantics not obvious from register names.
