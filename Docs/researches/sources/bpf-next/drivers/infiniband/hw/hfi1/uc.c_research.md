# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/uc.c

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/uc.c`
- Purpose: implements unreliable connected transport send construction (`hfi1_make_uc_req`) and receive handling (`hfi1_uc_rcv`) for SEND and RDMA WRITE traffic.
- Important symbols/configuration: `OP(x)` maps to UC opcodes; `hfi1_make_uc_req()` drives the sender state machine across `SEND_FIRST/MIDDLE/LAST` and `RDMA_WRITE_*`; `hfi1_uc_rcv()` validates PSN/opcode sequencing, copies payload into SGEs, and produces `ib_wc` completions.
- Dependencies: `hfi.h`, `verbs_txreq.h`, `qp.h`, rdmavt helpers (`rvt_get_swqe_ptr`, `rvt_send_complete`, `rvt_get_rwqe`, `rvt_copy_sge`, `rvt_put_ss`), AH/GRH helpers, SDMA wait checks, and shared packet-header builders.
- Integration role: UC shares the common HFI1 verbs send engine and packet receive dispatch from `verbs.c`, but keeps UC-specific state progression and no-ACK/no-retry semantics here.
- Risks/study notes: send-side error flushing is blocked if SDMA work is pending, so ordering depends on `priv->s_iowait`. Receive-side length validation differs between send and RDMA-write paths, and 16B packets rely on `extra_byte`/padding accounting being consistent with the hardware receive format.
