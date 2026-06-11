# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.c

Source group: `group-002436-3410837b6fdc`
Grouped report: `Docs/researches/groups/group-002436-3410837b6fdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/srq.c`
- Purpose: minimal SRQ (shared receive queue) support for T6, specifically initialization of SRQ bookkeeping and parsing firmware read replies.
- Important symbols/configuration: `t4_init_srq()` allocates `struct srq_data`, stores `srq_size`, initializes a completion and mutex; `do_srq_table_rpl()` handles `cpl_srq_table_rpl`, validates `status == CPL_CONTAINS_READ_RPL`, decodes fields with `SRQT_*` macros, writes them into `s->entryp`, then completes the wait.
- Dependencies/integration: depends on `adapter->srq`, CPL field extractors from `t4_msg.h`, and the layout/types from `srq.h`. This is an async firmware-response helper, not a datapath hot path.
- Risks: `s->entryp` must already point to valid caller-owned storage when a reply arrives; no visible bounds check against `srq_size` or decoded `idx`; reply status failures only log and still complete the waiter; decoded fields are stored into relatively small integer types defined in `srq.h`.
- Study notes: to understand actual SRQ operations, find the caller that sets `entryp`, sends the SRQ table read, and waits on `comp`; only the reply-side half is visible here.
