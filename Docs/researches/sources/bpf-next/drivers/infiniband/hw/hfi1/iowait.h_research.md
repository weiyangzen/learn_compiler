# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/iowait.h

Source group: `group-001981-12cddfab4ddf`
Grouped report: `Docs/researches/groups/group-001981-12cddfab4ddf_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/iowait.h`
- Purpose: interface and inline mechanics for the driver’s generic transmit-wait abstraction, including queueing, drain/wakeup, per-send-engine work items, and priority/starvation tracking.
- Important symbols/configuration: `struct iowait`, `struct iowait_work`, `IOWAIT_SES/IOWAIT_IB_SE/IOWAIT_TID_SE`, `IOWAIT_PENDING_*`, inline helpers like `iowait_schedule()`, `iowait_queue()`, `iowait_drain_wakeup()`, `iowait_get_desc()`, `iowait_get_priority()`.
- Dependencies: Linux lists/workqueues/waitqueues, `sdma_txreq.h`, and caller-provided callbacks for sleeping, waking, drained notification, and priority initialization.
- Integration role: this is a reusable queueing contract for higher-level senders. Owners embed `struct iowait`, attach overflow `sdma_txreq` lists to each leg, and let resource-shortage handlers sleep/queue/wake them without hard-coding SDMA or PIO policy in each user.
- Risks: comments note lock-context restrictions around callbacks, so misuse can deadlock; many helpers assume callers maintain list/count consistency; `iowait_queue()` fairness policy is intentionally biased by priority and starvation and can change throughput/latency behavior across users.
- Study notes: the header itself explains the model well. Focus on how one `iowait` tracks both backlog (`tx_head`, `count`, `tx_count`) and in-flight completions (`sdma_busy`, `pio_busy`), then compare against `iowait.c` for the non-inline pieces.
