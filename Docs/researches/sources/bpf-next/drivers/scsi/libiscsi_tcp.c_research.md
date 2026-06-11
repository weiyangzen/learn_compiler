# Research: sources/bpf-next/drivers/scsi/libiscsi_tcp.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libiscsi_tcp.c`
- Purpose: TCP data-path companion to `libiscsi`, handling iSCSI header/data receive parsing, digest verification, scatterlist mapping, R2T/Data-In sequencing, and Data-Out emission.
- Important symbols:
  - Debug knob: `debug_libiscsi_tcp` and `ISCSI_DBG_TCP`.
  - Segment engine: `iscsi_segment_init_linear()`, `iscsi_segment_seek_sg()`, `iscsi_tcp_segment_done()`, `iscsi_tcp_segment_unmap()`, digest helpers.
  - RX path: `iscsi_tcp_hdr_recv_prep()`, `iscsi_tcp_hdr_recv_done()`, `iscsi_tcp_hdr_dissect()`, `iscsi_tcp_recv_skb()`.
  - SCSI data handling: `iscsi_tcp_data_in()`, `iscsi_tcp_process_data_in()`, `iscsi_tcp_r2t_rsp()`.
  - TX path: `iscsi_tcp_task_init()`, `iscsi_tcp_task_xmit()`, `iscsi_tcp_get_curr_r2t()`.
  - Per-task R2T resource management: `iscsi_tcp_cleanup_task()`, `iscsi_tcp_r2tpool_alloc/free()`, `iscsi_tcp_set_max_r2t()`.
- Dependencies/integration:
  - Builds directly on `libiscsi` exports like `iscsi_complete_pdu()`, `iscsi_update_cmdsn()`, `iscsi_prep_data_out_pdu()`, `iscsi_requeue_task()`.
  - Depends on transport callbacks for actual socket send path: `session->tt->init_pdu()`, `xmit_pdu()`, `alloc_pdu()`.
  - Uses kernel TCP/SKB APIs, CRC32C, scatterlists, and SCSI command buffers.
- Risks:
  - Segment state is highly stateful; header/AHS/padding/digest transitions must remain exact or RX framing breaks.
  - Mapping logic distinguishes zero-copy sendpage-safe pages from mapped pages; misuse could trigger hardened usercopy or memory issues.
  - R2T sequencing is sensitive to races with early command completion; extra task refs are used to defend against that.
  - Some assumptions are explicit, e.g. login/text/reject payloads larger than `ISCSI_DEF_MAX_RECV_SEG_LEN` are treated as protocol failures.
- Study notes:
  - This file is the data-plane half of libiscsi; `libiscsi.c` decides what to send/complete, this file decides how bytes move and are validated.
  - Follow `tcp_conn->in.segment` lifecycle to understand RX.
  - `exp_datasn` is reused for both inbound DataSN and outbound R2TSN sequencing inside `iscsi_tcp_task`.
