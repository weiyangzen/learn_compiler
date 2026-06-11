# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.c

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_nvmetcp_fw_funcs.c`
- Purpose: builds firmware task contexts and SQEs for NVMe/TCP host read/write, init-connection-request, and cleanup tasks.
- Important symbols: `nvmetcp_is_slow_sgl()`, `init_scsi_sgl_context()`, `init_sqe()`, `init_default_nvmetcp_task()`, `init_ustorm_task_contexts()`, `init_rw_nvmetcp_task()`, and exported initializers `init_nvmetcp_host_read_task()`, `init_nvmetcp_host_write_task()`, `init_nvmetcp_init_conn_req_task()`, `init_cleanup_task_nvmetcp()`.
- Dependencies: firmware/common HSI headers for task-context layout, NVMe/TCP PDU and command structs, endian helpers, and storage SGL descriptors.
- Integration role: this is ABI-sensitive packing code. It translates OS-side task descriptions into the exact multi-storm context images and WQE metadata expected by firmware.
- Risks: several behaviors are tightly coupled to firmware quirks, especially the explicit `__swab32()` header copying called out as temporary. `init_cleanup_task_nvmetcp()` only emits an SQE and does not initialize the full task context, so callers must not expect a complete context image from it.
- Study notes: read/write tasks split SGL ownership between Ystorm transmit-side state and Mstorm receive-side state. “Slow I/O” is a specific firmware mode triggered by SGL shape, not just SGE count. `exp_data_acked` handling differs between host write and host read, which matters for transport progress accounting.
