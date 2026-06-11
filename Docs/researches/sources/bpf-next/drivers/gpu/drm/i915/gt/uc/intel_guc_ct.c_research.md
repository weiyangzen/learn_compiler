# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.c

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_ct.c`
- Purpose: implements GuC CTB command transport for H2G sends and G2H receives, including buffer allocation, registration, flow control, request/response fencing, event dispatch, and dead-CT diagnostics.
- Important symbols/config: fixed CTB layout sizes (`CTB_DESC_SIZE`, `CTB_H2G_BUFFER_SIZE`, `CTB_G2H_BUFFER_SIZE`), synchronous vs nonblocking send paths (`ct_send`, `ct_send_nb`), message parsing (`ct_read`, `ct_handle_hxg`), pending request tracking, tasklet/workqueue receive pipeline, and debug-only `CT_DEAD()` reporting.
- Dependencies/integration: sits between GuC firmware ABI (`intel_guc_fwif.h`) and higher-level handlers such as context reset, capture notification, crash/log flush, SLPC, and submission control; uses MMIO only for CT enable/disable and normal CTB traffic otherwise.
- Risks/study notes: concurrency is split across CTB spinlocks, request-list spinlock, tasklet, and worker; deadlock handling depends on space accounting and timely G2H release; `ct_deadlocked()` visibly initializes both `send` and `recv` descriptors from `ct->ctbs.send.desc`, which looks like a copy/paste hazard when interpreting diagnostics.
