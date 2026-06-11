# Research: sources/bpf-next/drivers/infiniband/core/uverbs_std_types_mr.c

Source group: `group-001970-fafb697e9dbe`
Grouped report: `Docs/researches/groups/group-001970-fafb697e9dbe_research.md`

## `sources/bpf-next/drivers/infiniband/core/uverbs_std_types_mr.c`
- Purpose: implements MR-related standard methods: advise MR, register regular MR, register dma-buf MR, register DM-backed MR, query MR, and destroy MR.
- Important symbols: `uverbs_free_mr()` calls `ib_dereg_mr_user`; `ADVISE_MR` parses advice/flags and an allocated SGE array; `DM_MR_REG` validates zero-based access and DM bounds; `REG_DMABUF_MR` registers from a dma-buf FD; `REG_MR` multiplexes normal userspace VA registration vs dma-buf registration and optional DMAH association; `QUERY_MR` copies back keys/length/IOVA.
- Dependencies/config: depends on driver ops `advise_mr`, `reg_dm_mr`, `reg_user_mr_dmabuf`, `reg_user_mr`, plus `ib_check_mr_access()`, `rdma_restrack`, PD/DM/DMAH object relations, and access-flag masks like `IB_ACCESS_SUPPORTED`.
- Integration role: central memory-registration layer tying PDs, DMs, dma-bufs, and optional DMAH hints into driver MR creation APIs.
- Risks: page-offset equality checks between `addr`/`fd_offset` and `iova` are strict; valid access flags differ between normal and dma-buf modes; object usecounts on PD/DM/DMAH must stay balanced across all destroy/error paths.
- Study notes: this file is the richest place to study evolving memory-registration ABI in the new ioctl framework, especially the coexistence of classic user VA MR and dma-buf-backed MR.
