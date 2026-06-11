# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_catas.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_catas.c`
- Purpose: catastrophic error polling and optional device reset orchestration.
- Important symbols: periodic poll interval `MTHCA_CATAS_POLL_INTERVAL`, global `catas_list`, ordered workqueue `catas_wq`, module parameter `catas_reset_disable`, `handle_catas()`, `catas_reset()`.
- Dependencies: timers, workqueues, PCI restart path `__mthca_restart_one()`, global `mthca_device_mutex`, RDMA event dispatch.
- Integration role: maps a firmware-provided catastrophic error buffer, polls it, emits `IB_EVENT_DEVICE_FATAL`, logs decoded error type, and optionally schedules restart.
- Risks: `mthca_stop_catas_poll()` unconditionally `list_del()`s the device entry after init set only `INIT_LIST_HEAD`; safe only if lifecycle ensures the list head is valid and not already removed. Reset work invalidates `dev` after restart call.
- Study notes: error-type decoding uses the top byte of the first catastrophic register after `swab32(readl(...))`, matching device endianness conventions used elsewhere.
