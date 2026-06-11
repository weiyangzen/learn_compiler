# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.c

Source group: `group-001984-8e81be651dfb`
Grouped report: `Docs/researches/groups/group-001984-8e81be651dfb_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/sdma.c`
- Purpose: full Send DMA backend. It initializes engines, programs CSRs, manages descriptor rings, submits/completes `sdma_txreq`s, performs engine/VL/CPU selection, and runs a large state machine for startup, halt, cleanup, freeze, and recovery.
- Important symbols/config: module params `sdma_descq_cnt`, `sdma_idle_cnt`, `mod_num_sdma`, `sdma_desct_intr`; state/event tables (`enum sdma_states/events`, `sdma_action_table`); ring progress/completion via `sdma_make_progress()`, `submit_tx()`, `sdma_send_txreq()`, `sdma_send_txlist()`; mapping control via `sdma_map_init()`, `sdma_select_engine_*()`, and per-CPU affinity RCU hash tables.
- Dependencies: DMA API, CSR accessors, RCU/rhashtable, workqueues/tasklets/timers, `iowait`, tracepoints, and hardware capability bits from `hfi.h`. It also assumes AHG descriptor semantics defined in `sdma.h`.
- Integration role: transport code hands built txreqs here; sysfs later exposes its CPU/VL affinity knobs. Error handling paths feed back into QP wakeups through `iowait` and flush aborted packets when an engine stops running.
- Risks/study notes: correctness depends on head/tail lock discipline plus `seqlock_t`; software/hardware head synchronization has special idle-interrupt handling; non-running submission paths redirect txreqs into a flush list; CPU-affinity maps use mutex + RCU + rhashtable and are easy to reason about only if read as a separate subsystem.
