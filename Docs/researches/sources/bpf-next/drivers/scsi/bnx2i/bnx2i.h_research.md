# Research: sources/bpf-next/drivers/scsi/bnx2i/bnx2i.h

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i.h`
Purpose: central private header for the `bnx2i` driver, defining driver-wide constants, core structs, queue abstractions, endpoint state bits, stats helpers, and external APIs.

Important symbols/configuration: driver limits (`ISCSI_MAX_*`, `BNX2I_*_WQES_*`, `MAX_BD_LENGTH`, `BD_SPLIT_SIZE`), stats macros `GET_STATS_64`/`ADD_STATS_64`, major structs `generic_pdu_resc`, `io_bdt`, `bnx2i_cmd`, `bnx2i_conn`, `iscsi_cid_queue`, `bnx2i_hba`, `qp_info`, `bnx2i_endpoint`, `bnx2i_work`, `bnx2i_percpu_s`, and endpoint state flags `EP_STATE_*`.

Dependencies: kernel core APIs, SCSI/libiscsi/transport_iSCSI, CNIC interface, Broadcom mailbox definitions, and the HSI headers above.

Integration role: binds Linux SCSI/iSCSI abstractions to hardware-facing queue/context structures. Nearly every visible source file includes it and relies on its state layout and exported prototypes.

Risks: some fields are shared across IRQ/bottom-half/kthread/control paths (`work_cnt`, endpoint state, queue pointers), so locking assumptions matter. The 32-bit vs non-32-bit stats macro split also affects concurrency behavior.

Study notes: read the struct comments carefully; they are unusually informative and describe the queue model, endpoint lifecycle, and ownership boundaries better than the C code alone.
