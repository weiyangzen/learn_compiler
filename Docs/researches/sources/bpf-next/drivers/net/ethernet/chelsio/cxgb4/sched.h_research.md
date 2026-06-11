# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.h

Source group: `group-002435-7b964ec1e6e0`
Grouped report: `Docs/researches/groups/group-002435-7b964ec1e6e0_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/sched.h`
- Purpose: scheduling subsystem types, constants, inline capability checks, and public prototypes.
- Important symbols/config: `SCHED_CLS_NONE`, `FW_SCHED_CLS_NONE`, `SCHED_MAX_RATE_KBPS`; bind types `SCHED_QUEUE` and `SCHED_FLOWC`; `struct ch_sched_class` with stored params, bind type, entry list, and refcount; `struct sched_table` flexible array; `can_sched()` and `valid_class_id()`.
- Dependencies: Linux spinlock/atomic types, `struct ch_sched_queue`, `struct ch_sched_flowc`, `struct ch_sched_params` from broader driver headers.
- Integration role: interface consumed by tc matchall, mqprio, and other cxgb4 code needing traffic-class manipulation.
- Risks: class IDs are local to each port’s `sched_tbl`; callers must validate against per-port table size, not a global adapter limit.
- Study notes: this header is the compact map of the scheduling model before reading the implementation.
