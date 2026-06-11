# Research: sources/bpf-next/drivers/mmc/host/mmc_hsq.c

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/mmc_hsq.c`
- Purpose: generic MMC host software queue (HSQ) implementation that layers a small tagged queue on top of standard or atomic host request callbacks and exposes it through the CQE-style MMC interface.
- Important symbols: `mmc_hsq_request()` enqueues by tag, `mmc_hsq_pump_requests()` dispatches the next request when the host is idle, `mmc_hsq_finalize_request()` completes the in-flight slot and wakes/pumps the queue, and `mmc_hsq_modify_threshold()` dynamically raises `mmc->hsq_depth` for certain 4 KiB write patterns.
- Configuration behavior: queue depth is normally 2 but is raised to 5 when two queued 4 KiB write requests are present; retry-on-`-EBUSY` from `request_atomic()` is offloaded to `retry_work` to avoid expensive atomic-context retries.
- Dependencies: MMC host/CQE core, workqueues, wait queues, and spinlocks; it relies on host drivers calling back into `mmc_hsq_finalize_request()` when a request really completes.
- Integration role: this file supplies `mmc_cqe_ops` for hosts that want software queueing without hardware CQE, bridging CQE-facing core code to ordinary host `request`/`post_req` implementations.
- Risks/study notes: correctness depends on precise ownership of `hsq->mrq`, `slot[tag].mrq`, and `tag_slot[]` under spinlock. Recovery mode (`recovery_halt`) blocks queueing and dispatch, so hosts must pair recovery start/finish correctly or the queue will stall.
