# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_cxt.h

Source group: `group-002614-9a36e3410a52`
Grouped report: `Docs/researches/groups/group-002614-9a36e3410a52_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_cxt.h`
- Purpose: public/internal interface for the QED context manager, exposing CID/TID query/allocation APIs and the core layout/state structs consumed by `qed_cxt.c` and the rest of the driver.
- Important exported APIs: `qed_cxt_set_pf_params()`, `qed_cxt_cfg_ilt_compute()`, `qed_cxt_tables_alloc()`, `qed_cxt_hw_init_common()`, `qed_cxt_hw_init_pf()`, CID acquire/release helpers, `qed_cxt_dynamic_ilt_alloc()`, `qed_cxt_free_proto_ilt()`, `qed_cxt_get_cid_info()`, `qed_cxt_get_tid_mem_info()`, `qed_cxt_get_task_ctx()`.
- Key structural contracts: `struct qed_cxt_mngr` owns per-protocol `conn_cfg`, per-client ILT geometry, VF counts, CID acquisition bitmaps, ILT shadow DMA descriptors, mutex for dynamic allocation, Searcher T2 info, and SRQ counts.
- ILT/block configuration is encoded in `struct qed_ilt_client_cfg` and `struct qed_ilt_cli_blk`; note `total_size == 0` means inactive. Macros like `ILT_CLI_PF_BLOCKS`, `ILT_CLI_VF_BLOCKS`, `CDUT_SEG_BLK()`, and `CDUT_FL_SEG_BLK()` define the block index ABI shared with the implementation.
- Protocol/task layout constants: `MAX_CONN_TYPES == PROTOCOLID_COMMON`, `NUM_TASK_TYPES == 2`, `NUM_TASK_PF_SEGMENTS == 4`, `NUM_TASK_VF_SEGMENTS == 1`, `TASK_SEGMENTS == 5`. `QED_CXT_TCP_ULP_TID_SEG`, `QED_CXT_ROCE_TID_SEG`, and `QED_CXT_FCOE_TID_SEG` alias protocol IDs directly into segment IDs.
- Dependencies: includes `linux/qed/qed_if.h`, `qed_hsi.h`, and `qed.h`, so the header sits at the driver/HSI boundary and exposes firmware/hardware-facing types (`enum protocol_type`, `phys_mem_desc`, `qed_hwfn`, `qed_ptt`).
- Risks/study notes: some fields appear reserved for external consumers or future use (`dynamic_line_offset`, page counters in `qed_cxt_mngr`), so readers should confirm which members are actively maintained in the C file. This header is the quickest map of the context manager’s in-memory model.
