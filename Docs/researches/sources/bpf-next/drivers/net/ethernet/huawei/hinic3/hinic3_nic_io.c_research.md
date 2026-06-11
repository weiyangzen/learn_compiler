# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_nic_io.c`
- **Purpose:** Owns NIC I/O lifecycle for queue pairs: alloc/free of NIC I/O state, doorbells, CI table DMA memory, SQ/RQ work queues, and hardware queue-context programming.
- **Important symbols/config:** `HINIC3_CI_TABLE_SIZE`, `HINIC3_Q_CTXT_MAX` batch limit, SQ/RQ context structs mirroring firmware layout, PFN/bitfield packing macros, default CI coalescing/drop thresholds, `WQ_PAGE_PFN`/`WQ_BLOCK_PFN`.
- **Dependencies/integration:** Calls into HW/firmware layers (`hinic3_set_func_svc_used_state`, `hinic3_cmdq_direct_resp`, `hinic3_set_root_ctxt`, `hinic3_set_ci_table`), WQ allocator (`hinic3_wq_create/destroy`), and NIC feature discovery. `hinic3_init_qps()` wires software queues to doorbell and CI memory prepared here.
- **Risks/study notes:** Context packing is hardware-ABI-sensitive; wrong endian/bit placement breaks queue bring-up. `clean_qp_offload_ctxt()` uses `||`, so the second cleanup only runs if the first succeeded. Queue init assumes queue 0 depths represent all queues when setting root context.
