# Research: sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.c

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/erdma/erdma_verbs.c`
Purpose: main RDMA verbs implementation for the ERDMA driver. It wires the device into ib_core for PD/QP/CQ/MR/AH lifecycle, port/device queries, user context setup, mmap doorbells, GID/PKey handling, and hardware stats.

Important symbols/configuration:
- Command builders and submitters: `create_qp_cmd()`, `create_cq_cmd()`, `regmr_cmd()`, `erdma_set_gid()`, `erdma_set_mtu()`, all funneled through `erdma_post_cmd_wait()`.
- Resource allocation helpers: `erdma_alloc_idx()` / `erdma_free_idx()` manage bitmap-backed PD/STag/AH IDs.
- Memory translation handling: `erdma_create_mtt()`, `get_mtt_entries()`, `put_mtt_entries()`, `assemble_qbuf_mtt_for_cmd()` implement inline vs DMA-backed MTT programming for user buffers and MRs.
- Split kernel/user resource paths are pervasive: `init_kernel_qp()` vs `init_user_qp()`, `erdma_init_kernel_cq()` vs `erdma_init_user_cq()`, `rdma_is_kernel_res()` decides which ABI path is active.
- QP state translation tables `ib_qps_to_erdma_qps` / `erdma_qps_to_ib_qps` bridge ib_core states to ERDMA iWARP/RoCEv2-specific state machines.

Dependencies:
- Heavy use of RDMA core APIs: `ib_umem_get()`, `ib_sg_to_pages()`, `rdma_user_mmap_entry_*()`, `ib_copy_validate_udata_in()`, `ib_copy_to_udata()`, `ib_modify_qp_is_ok()`.
- PCI/DMA primitives: `dma_alloc_coherent()`, `dma_pool_zalloc()`, `dma_map_single()`, `dma_map_page()`, `dma_unmap_*()`.
- Internal driver contracts from `erdma.h`, `erdma_cm.h`, and firmware ABI fields/macros from `rdma/erdma-abi.h`.

Integration role:
- This is the driver’s control-plane core: userspace and kernel clients enter here through ibverbs operations, and this code turns those requests into ERDMA command queue transactions and DMA-visible resource layouts.
- The file also exposes port metadata and event/stat plumbing expected by the RDMA subsystem.

Risks:
- `alloc_db_resources()` appears to assign returned extended doorbell offsets into `ctx->cdb`/`ctx->rdb` in swapped order (`cdb <- rdb_off`, `rdb <- cdb_off`), which is worth validating against the hardware ABI.
- Several paths rely on `dev->netdev` being present when deriving MTU or GUID-like data; some call sites guard it, some do not.
- MTT setup is complex and hardware-shape-sensitive: inline entries, continuous DMA buffers, scatter/vmalloc-backed multi-level tables, and page-size negotiation all have different command encodings.
- Cleanup is manual and multi-stage; correctness depends on matching XA removal, DMA unmap, umem release, dbrecord unmap, and refcount/completion sequencing.

Study notes:
- Read this alongside the ERDMA command/ABI definitions to understand `FIELD_PREP/FIELD_GET` encodings.
- Follow one end-to-end path first, e.g. userspace QP create: udata parse -> `init_user_qp()` -> MTT/dbrecord mapping -> `create_qp_cmd()` -> response marshalling.
- The RoCEv2 path is richer than iWARP here; QP modify/query logic and AH/GID handling are mostly RoCEv2-specific.
