# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/exp_rcv.c

Source group: `group-001980-4cecfae3f60f`
Grouped report: `Docs/researches/groups/group-001980-4cecfae3f60f_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/exp_rcv.c`
- Purpose: expected-receive TID group lifecycle for a receive context.
- Important symbols: `hfi1_exp_tid_group_init()` initializes the three TID set lists; `hfi1_alloc_ctxt_rcv_groups()` allocates `rcd->groups` and populates free-group bookkeeping from `expected_base` and `group_size`; `hfi1_free_ctxt_rcv_groups()` tears the structure down and clears TIDs.
- Dependencies: `exp_rcv.h`, `trace.h`, and `hfi1_clear_tids()` from elsewhere in the driver.
- Integration role: this is setup/teardown plumbing for expected receive resources rather than active receive datapath logic.
- Risks: `ngroups` is integer-divided from `expected_count / group_size`, so correctness depends on upstream validation that the count is an exact multiple. Lifetime is explicitly limited to kernel contexts and a base user context.
- Study notes: pair this with the TID encoding/manipulation helpers in `exp_rcv.h` and the receive/TID programming paths elsewhere.
