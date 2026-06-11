# Research: sources/bpf-next/drivers/infiniband/hw/irdma/puda.c

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/puda.c`
- Purpose: implements PUDA transport support for iRDMA “privileged/unreliable datagram” paths, specifically ILQ and IEQ resource setup, buffer pooling, CQ polling, send/receive WQE programming, and IEQ partial-FPDU reassembly.
- Important symbols:
  - Buffer pool and RQ plumbing: `irdma_puda_get_bufpool`, `irdma_puda_ret_bufpool`, `irdma_puda_post_recvbuf`, `irdma_puda_replenish_rq`.
  - Resource lifecycle: `irdma_puda_create_rsrc`, `irdma_puda_dele_rsrc`, `irdma_puda_cq_create`, `irdma_puda_qp_create`.
  - Completion path: `irdma_puda_poll_info`, `irdma_puda_poll_cmpl`, `irdma_puda_send`, `irdma_puda_send_buf`.
  - IEQ-specific logic: `irdma_ieq_receive`, `irdma_ieq_handle_exception`, `irdma_ieq_process_fpdus`, `irdma_ieq_handle_partial`, `irdma_ieq_cleanup_qp`.
- Dependencies:
  - Heavy dependence on `type.h`/`user.h` ring, CQ/QP, and device structs.
  - Uses UDA/PUDA bitfields and macros from `defs.h`, `puda.h`, and `uda*` headers.
  - Calls external helpers not shown here for TCP/IP parsing, CRC validation, AH management, QoS/work scheduler integration, and CQP commands.
- Integration role:
  - Bridges software buffer management with hardware QP/CQ programming for ILQ/IEQ.
  - IEQ path reconstructs MPA FPDUs from exception packets and loops them back through PUDA send for further processing.
  - Supports both direct CQP WQE programming and higher-level create/destroy helpers depending on `dev->ceq_valid`.
  - Contains explicit Gen1 vs Gen2 hardware branches for CQE layout, WQE fields, AH use, and receive/send header handling.
- Risks:
  - Concurrency is delicate: buffer pool, pending TX list, CQ state, and per-QP IEQ partial state are split across different locks and lockless counters.
  - DMA ordering is correctness-critical; many paths rely on `dma_wmb`/`dma_rmb` and per-buffer sync calls.
  - `irdma_puda_send_buf()` comments “sync buffer for use by device” but calls `dma_sync_single_for_cpu`, which is worth scrutiny.
  - `irdma_puda_ret_bufpool()` increments `avail_buf_count` outside the spinlock, so the counter is only approximate under contention.
  - `irdma_puda_create_rsrc()` overwrites `info->count = 1`, so caller-supplied count is ignored in this visible implementation.
- Study notes:
  - Read in order: resource create/destroy, CQ poll path, then IEQ partial-FPDU flow.
  - Track `rxq_invalid_cnt`, `rx_wqe_idx`, and `compl_rxwqe_idx`; they drive receive buffer recycling.
  - For IEQ, follow `pfpdu->rxlist`, `rcv_nxt`, `fps`, and `ah` creation to understand when reassembly can progress.
