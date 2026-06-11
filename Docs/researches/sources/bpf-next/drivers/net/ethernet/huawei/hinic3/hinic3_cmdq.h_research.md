# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_cmdq.h`
- Purpose: declares the hinic3 CMDQ wire structures, queue/container types, command buffer objects, and public APIs.
- Important symbols: `CMDQ_DEPTH`, `struct cmdq_wqe` with `static_assert(sizeof(struct cmdq_wqe) == 64)`, `enum hinic3_cmdq_type`, `enum hinic3_cmdq_cmd_type`, `struct hinic3_cmd_buf`, `struct hinic3_cmdq_cmd_info`, `struct hinic3_cmdq`, and `struct hinic3_cmdqs`.
- Dependencies: includes `hinic3_hw_intf.h` and `hinic3_wq.h`, so it sits at the intersection of hardware interface and generic queue memory.
- Integration role: defines both the hardware descriptor layout and the software bookkeeping needed to correlate queue slots with pending synchronous commands.
- Risks: `cmd_info` stores raw pointers to stack-managed completion/error/direct-response storage from submitters, so lifetime is only safe because submission is synchronous and protected by flush/timeout logic.
- Study notes: the header makes clear that all CMDQ WQEs are fixed 64-byte units in hinic3, unlike the more varied legacy descriptor ecosystem.
