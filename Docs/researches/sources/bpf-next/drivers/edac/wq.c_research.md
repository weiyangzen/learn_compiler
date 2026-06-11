# Research: sources/bpf-next/drivers/edac/wq.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/wq.c`
- Purpose: tiny EDAC-internal ordered workqueue wrapper used by polling-style EDAC components.
- Important symbols/config: `wq` is a global ordered reclaimable workqueue named `"edac-poller"`; exported helpers are `edac_queue_work()`, `edac_mod_work()`, `edac_stop_work()`, `edac_workqueue_setup()`, and `edac_workqueue_teardown()`.
- Dependencies/integration: wraps generic kernel workqueue APIs and is intended for use by other EDAC modules through `edac_module.h`.
- Risks: single global ordered queue serializes all EDAC delayed work, which simplifies ordering but can become a bottleneck. `edac_stop_work()` always flushes the entire queue after canceling one work item.
- Study notes: this file is infrastructure, not hardware-facing logic.
