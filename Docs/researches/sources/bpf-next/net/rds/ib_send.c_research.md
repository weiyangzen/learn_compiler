# Research: sources/bpf-next/net/rds/ib_send.c

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/ib_send.c`
- Purpose: IB transport transmit path for normal SEND frames, RDMA READ/WRITE WRs, and atomic WRs, plus completion-side unmapping and credit handling.
- Important symbols: `rds_ib_xmit` fragments an `rds_message` into SEND WRs, adds extension headers/ACK/credits, and maps SGs once per message; `rds_ib_xmit_rdma` and `rds_ib_xmit_atomic` build specialized WR chains; `rds_ib_send_cqe_handler` walks completed ring entries and releases message ownership.
- Dependencies/integration/risks: tightly coupled to `message.c`, `rdma.c`, `ib_ring.c`, and header flags in `rds.h`; uses `i_credits` atomic packing for send credits and advertised posted credits; risks include partial ring/credit rollback, ownership handoff via `m_final_op`, and signal suppression bugs causing stalled completions.
