# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.c

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.c`
- Purpose: implements the 3rd-generation driver’s command queue subsystem, including DMA-backed command buffers, WQE construction, synchronous command submission, CEQ-driven completion handling, queue context programming, reinit, and teardown.
- Important symbols: `hinic3_alloc_cmd_buf/free_cmd_buf`, `hinic3_cmdq_direct_resp`, `hinic3_cmdq_detail_resp`, `hinic3_cmdq_ceq_handler`, `hinic3_cmdqs_init/free`, `hinic3_reinit_cmdq_ctxts`, and many local helpers around WQE/control/header encoding. `cmd_infos[]` is the key software shadow tying queue slots to completions, buffers, and timeout handling.
- Dependencies: uses `hinic3_wq`, CEQ handling, HWDB allocation, management mailbox transport, DMA pool allocation, completion primitives, and Linux `FIELD_PREP/GET`. Unlike legacy `hinic`, the visible format is little-endian, with explicit comments about hardware byte swapping.
- Integration role: this is the main control-plane transport for hinic3. Callers prepare `hinic3_cmd_buf` payloads, submit to the sync CMDQ, and optionally receive direct or buffer responses while CEQ completions advance the queue.
- Risks: timeout handling is deliberately complex, with distinctions among real timeout, fake timeout, and force-stop to avoid use-after-free of command buffers. Queue enable/disable state is global in `cmdqs`, so device removal/reset paths must stop new submissions before flushing. Command queue context setup depends on whether the WQ uses 0-level or 1-level CLA, which changes PFN programming and block allocation.
- Study notes: read the synchronous path in this order: `hinic3_cmdq_direct_resp/detail_resp` -> `cmdq_sync_cmd_exec` -> `cmdq_set_lcmd_wqe` -> CEQ handler/completion path. The comments around `hinic3_cmdq_buf_swab32` in `hinic3_common.c` explain part of the ABI model.
