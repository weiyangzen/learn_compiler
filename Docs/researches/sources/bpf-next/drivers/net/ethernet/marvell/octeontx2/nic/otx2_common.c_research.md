# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.c

Source group: `group-002540-55ac46bf2368`
Grouped report: `Docs/researches/groups/group-002540-55ac46bf2368_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_common.c`
- Purpose: shared NIC core for PF/VF drivers. It handles mailbox-driven hardware setup, stats, MAC/MTU config, RSS/LSO setup, NPA/NIX queue/pool creation, TX scheduling, backpressure, DMA buffer management, and common mailbox response handlers.
- Important symbols: hardware config paths (`otx2_attach_npa_nix`, `otx2_config_npa`, `otx2_config_nix`, `otx2_config_nix_queues`), queue/aura/pool init (`otx2_rq_init`, `otx2_sq_init`, `otx2_cq_init`, `otx2_aura_*`, `otx2_pool_*`), RSS/LSO (`otx2_rss_init`, `otx2_set_flowkey_cfg`, `otx2_setup_segmentation`), scheduler config (`otx2_txsch_alloc`, `otx2_txschq_config`), stats/MAC helpers, and XFRM-aware DMA mapping (`otx2_dma_map_skb_frag`, `otx2_dma_unmap_skb_frags`).
- Dependencies: broad coupling to AF mailbox protocol, PCI/MSI-X, page_pool/XDP/XSK, XFRM, DCB/PFC, and silicon-specific ops via `pfvf->hw_ops`.
- Integration role: this is the central implementation layer shared by `otx2_pf.o`, `otx2_vf.o`, CN10K/CN20K specializations, and optional IPsec/MACsec/XDP features.
- Risks: the file mixes many responsibilities and many init paths allocate several resources before returning on failure, so cleanup correctness depends on external callers. `otx2_dma_map_skb_frag()` can call `skb_unshare()` for XFRM traffic without returning the possibly new `skb` to the caller, which is a visible ownership hazard. `sq->sqe_size = NIX_SQESZ_W16 ? 64 : 128;` is constant-conditioned in the prompt, not runtime-conditioned, which looks suspicious. Feature behavior is heavily shaped by compile-time options (`CONFIG_DCB`, AF_XDP, XFRM).
- Study notes: the `hw_ops` indirection is the key architectural seam. Read this file alongside `cn10k.c` and `cn20k.c` to see which behaviors are generic and which are silicon-specific overrides.
