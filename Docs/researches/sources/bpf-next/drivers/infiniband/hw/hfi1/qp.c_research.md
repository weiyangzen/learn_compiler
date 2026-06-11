# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/qp.c

Source group: `group-001983-37dc663a66a9`
Grouped report: `Docs/researches/groups/group-001983-37dc663a66a9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/qp.c`
- Purpose: HFI1-specific QP integration on top of `rdmavt`: work-request validation/setup, send scheduling, SDMA/PIO wait handling, QP-private allocation, debug dumping, migration, quiesce/reset/error handling, and MTU/send-path mapping.
- Important symbols/config: `hfi1_post_parms[]` describes supported WR opcodes and driver-specific flags; `hfi1_check_modify_qp()` validates AV/alternate path SC mappings against SDMA engines and send contexts; `hfi1_setup_wqe()` enforces MTU/piothreshold behavior; `hfi1_schedule_send()` and `_hfi1_schedule_send()` drive the two-leg send engine via `iowait`; `qp_to_sdma_engine()` and `qp_to_send_context()` select runtime transport resources.
- Dependencies/integration: depends heavily on `rdmavt`, `sdma`, `pio`, `verbs_txreq`, and TID RDMA helpers. `struct hfi1_qp_priv` owns the `iowait` state machine, AHG state, and send-resource selections consumed by the send engines.
- Risks: synchronization is spread across `qp->s_lock`, `r_lock`, `s_hlock`, seqlocks on waiter lists, and `iowait` internal state. The code carefully distinguishes first-leg IB send work and second-leg TID work; busy-flag handling in `hfi1_qp_unbusy()` is easy to get wrong because it prevents missed reschedules. SMI/VL15 and piothreshold cases are special-cased throughout.
- Study notes: read the send path as resource arbitration, not just queue handling: WQEs are mapped to SC/SDMA resources, then either posted immediately or parked on `iowait`. `qp_iter_print()` is useful as a state inventory because it exposes many of the runtime counters and selected resources in one place.
