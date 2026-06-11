# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.h

Source group: `group-001986-ddc6f067156c`
Grouped report: `Docs/researches/groups/group-001986-ddc6f067156c_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/user_sdma.h`
- Purpose: declares the userspace SDMA ABI helpers, queue/request structures, and small header-manipulation utilities.
- Important symbols/configuration: request field extractors `req_opcode/version/iovcnt`, `AHG_KDETH_*`, `PBC2LRH/LRH2PBC`, `ahg_header_set()`, `TXREQ_FLAGS_REQ_ACK`, `TXREQ_FLAGS_REQ_DISABLE_SH`, `enum pkt_q_sdma_state`, and the main structs `hfi1_user_sdma_pkt_q`, `hfi1_user_sdma_comp_q`, `user_sdma_request`, `user_sdma_txreq`.
- Dependencies: `common.h`, `iowait.h`, `user_exp_rcv.h`, `mmu_rb.h`, `pinning.h`, `sdma.h`, Linux wait/device headers, and packet header definitions from the HFI1 core.
- Integration role: shared type layer for `user_sdma.c` and any callers allocating queues or consuming completion entries.
- Risks/study notes: several structs are cacheline-aligned because fields are touched from both process and interrupt context. `MAX_VECTORS_PER_REQ` and `MAX_PKTS_PER_QUEUE` are hard limits that shape both validation and fairness.
