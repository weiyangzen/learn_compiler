# Research: sources/bpf-next/drivers/scsi/bnx2i/bnx2i_hwi.c

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_hwi.c`
Purpose: hardware-interface implementation for `bnx2i`: queue sizing, queue/page-table allocation, doorbell ringing, KWQE/SQ WQE construction, CQE processing, KCQE dispatch, CNIC callbacks, and endpoint doorbell mapping.

Important symbols/configuration: send paths `bnx2i_send_iscsi_*`, queue helpers `bnx2i_arm_cq_event_coalescing`, `bnx2i_get_rq_buf`, `bnx2i_put_rq_buf`, `bnx2i_ring_sq_dbell`, `bnx2i_alloc_qp_resc/free_qp_resc`, `setup_qp_page_tables`, init handshake `bnx2i_send_fw_iscsi_init_msg`, completion handlers `bnx2i_process_*`, fastpath/kcqe handlers `bnx2i_fastpath_notification`, `bnx2i_indicate_kcqe`, and exported `bnx2i_cnic_cb`.

Dependencies: `bnx2i.h`, libiscsi task/session helpers, CNIC submit/notification callbacks, DMA coherent memory, per-CPU kthreads, PCI BAR/ioremap access.

Integration role: this is the concrete firmware transport layer. It formats HSI structures into SQ/KWQ buffers, maps hardware queues and doorbells, consumes CQEs/KCQEs from firmware, and turns them into libiscsi completions or recovery actions.

Risks: binary-layout sensitivity is extreme because the code casts DMA queue memory directly to HSI structs. Queue index wrap/sequence handling (`cqe_exp_seq_sn`, RQ high bit, CQ DB `sqn`) is easy to break. Completion processing spans softirq and per-CPU kthreads; ordering assumptions matter, especially the “no out-of-order completion” comment in `bnx2i_queue_scsi_cmd_resp()`. Error handling often logs and continues, so latent state corruption may propagate.

Study notes: separate the two planes while reading: KWQE/KCQE control-plane with CNIC, and SQ/CQ/RQ fast path with per-connection QPs. Also distinguish 570x vs 57710 behavior; many branches exist only for BAR layout, page-table encoding, or doorbell semantics.
