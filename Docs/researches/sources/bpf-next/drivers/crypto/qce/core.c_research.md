# Research: sources/bpf-next/drivers/crypto/qce/core.c

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/core.c`
- Purpose: top-level Qualcomm CE platform driver and async request scheduler.
- Important symbols/configuration: queue length `QCE_QUEUE_LENGTH`, algorithm ops table `qce_ops[]`, request serialization in `qce_handle_queue()`, completion work `qce_req_done_work()`, and probe-time resource setup including clocks, interconnect bandwidth, DMA, and algorithm registration.
- Dependencies: QCE DMA/common/algorithm modules, crypto queue API, platform resources, clocks, ICC bandwidth API.
- Integration role: owns the single active hardware request, dispatches by crypto algorithm type, and exposes `async_req_enqueue` / `async_req_done` callbacks to per-algorithm frontends.
- Risks/study notes: rollback in `devm_qce_register_algs()` appears buggy because the inner cleanup loop calls `ops->unregister_algs(qce)` instead of `qce_ops[j]->unregister_algs(qce)`; queue depth is 1, so backlog behavior matters under concurrency.
