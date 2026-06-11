# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.c`
- Purpose: outbound IPsec XFRM offload for CN10K-class devices using a CPT LF plus NIX/CPT shared scatter-gather handling.
- Important symbols: CPT lifecycle helpers (`cn10k_outb_cptlf_attach/alloc/config/init/clean`), SA programming (`cn10k_outb_prepare_sa()`, `cn10k_outb_write_sa()`), XFRM hooks (`cn10k_ipsec_add_state`, `cn10k_ipsec_del_state`), transmit fast path (`cn10k_ipsec_transmit()`), and SG builder `otx2_sqe_add_sg_ipsec()`.
- Dependencies: Linux XFRM/offload APIs, mailbox resource attach/CPT alloc messages, CN10K LMT flush path, DMA-coherent queues, and `cn10k_ipsec.h` raw CPT/IPsec structs.
- Integration role: optional PF feature behind `CONFIG_XFRM_OFFLOAD`. It allocates one outbound CPT LF, exposes `NETIF_F_HW_ESP`, stores per-SA contexts in `qmem`, and emits CPT instructions alongside normal NIX SQEs.
- Risks: only outbound ESP AES-GCM with `seqiv` is supported; inbound offload is explicitly unsupported. `cn10k_outb_cptlf_iq_disable()` appears to read both `nq_ptr` and `dq_ptr` using `CPT_LF_Q_GRP_PTR_DQ_PTR`, which looks like a visible bug. The CPT availability state machine is spin/poll based (`mdelay`, `usleep_range`, timeout loops). `otx2_dma_map_skb_frag()` may unshare an XFRM skb internally, which makes SG ownership subtle for callers that still retain the old `skb` pointer.
- Study notes: the transmit path packs CPT SG immediately before the NIX SQE so one DMA region can satisfy both engines. The SA write path endian-swaps the SA image before issuing the `WRITE_SA` CPT opcode.
