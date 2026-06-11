# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_mem.c

Source group: `group-003227-f018fe94f249`
Grouped report: `Docs/researches/groups/group-003227-f018fe94f249_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_mem.c`
- Purpose: owns lpfc’s DMA pools, mempools, safety pools, and buffer/container allocation helpers for mailbox, receive, HBQ, RRQ, and NVMe target data paths.
- Important symbols/configuration: pool sizing constants (`LPFC_MBUF_POOL_SIZE`, `LPFC_MBX_POOL_SIZE`, `LPFC_RRQ_POOL_SIZE`, etc.); `lpfc_mem_alloc`/`lpfc_mem_free`/`lpfc_mem_free_all` are the lifecycle core; `lpfc_mem_alloc_active_rrq_pool_s4` sizes an RRQ bitmap pool from `max_xri`.
- Allocation model: mailbox DMA buffers use `lpfc_mbuf_pool` plus a lock-protected “safety pool” fallback exposed through `lpfc_mbuf_alloc`/`__lpfc_mbuf_free`/`lpfc_mbuf_free`. SLI3 HBQ and SLI4 receive buffers wrap DMA storage in small heap containers (`hbq_dmabuf`, `rqb_dmabuf`).
- Dependencies/integration: used directly by mailbox code (`lpfc_mbox_rsrc_cleanup`, SLI4 config cleanup), receive queue logic (`lpfc_rq_buf_free` reposts buffers instead of freeing them), and optional features like NVMe target mode and XLane device data tracking.
- Risks: cleanup order matters because objects may still sit on mailbox queues or `phba->luns`; `lpfc_mem_free_all` explicitly drains those before pool destruction. `lpfc_in_buf_free` has mode-dependent behavior: SLI3 HBQ buffers may be reposted/freed via HBQ logic, while non-HBQ paths free the mbuf wrapper. Repost failure in `lpfc_rq_buf_free` turns into hard free plus error logging, so queue health directly affects buffer lifetime.
- Study notes: this file is the ownership map for “who frees what”; understanding any mailbox or receive-buffer path usually requires checking the matching helper here.
