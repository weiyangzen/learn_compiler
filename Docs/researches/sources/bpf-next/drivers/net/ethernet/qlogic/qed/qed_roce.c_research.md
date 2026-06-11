# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_roce.c`
- Purpose: implements RoCE-specific QP lifecycle, async event handling, GID/MAC packing, protocol-specific hardware setup, DPM/DCBX interaction, and destroy/query/modify flows used by the generic RDMA layer.
- Important symbols: async dispatcher `qed_roce_async_event()`, CID allocation `qed_roce_alloc_cid()`, real-CID tracking helpers, requester/responder ramrod builders `qed_roce_sp_create_*()`, modifiers `qed_roce_sp_modify_*()`, destroy/query flows, and setup/init helpers `qed_roce_setup()` / `qed_roce_init_hw()`.
- Dependencies: depends on `qed_rdma_info`, SPQ ramrods, DMA-coherent ORQ/IRQ allocation, DCBX priority-to-TC mapping, LL2/parser registers, and firmware event formats.
- Integration role: RoCE protocol backend for `qed_rdma.c`. It owns paired responder/requester offload semantics and the asynchronous CID-release model.
- Risks: CID allocation assumes adjacent responder/requester IDs; failure to preserve adjacency is treated as fatal. Destroy is split across sync and async phases, so resource lifetime extends past some API returns. The stop path waits for `real_cid_map` to drain with a timeout, which can leave a warning and forced cleanup if firmware events do not arrive.
- Study notes: QPs are modeled as paired contexts: even ICID responder, odd ICID requester. `qed_rdma_copy_gids()` special-cases RoCEv2/IPv4 by placing IPv4 in the highest dword and zeroing the rest, matching firmware layout expectations.
