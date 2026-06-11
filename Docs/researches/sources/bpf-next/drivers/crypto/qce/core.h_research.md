# Research: sources/bpf-next/drivers/crypto/qce/core.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/core.h`
- Purpose: shared core device and algorithm-ops structure declarations for QCE.
- Important symbols: `struct qce_device` encapsulates queue/lock/work/current request, MMIO base, clocks, ICC path, DMA data, burst sizing, and algorithm callbacks; `struct qce_algo_ops` defines registration/unregistration/request-dispatch hooks per crypto type.
- Dependencies/integration: forms the contract between `core.c` and algorithm modules.
- Risks/study notes: request completion is centralized in `qce_req_done_work`, so algorithm modules must only set `qce->result` and call `async_req_done`.
