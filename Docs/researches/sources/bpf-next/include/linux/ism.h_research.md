# Research: sources/bpf-next/include/linux/ism.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/ism.h`
Purpose: internal shared memory subsystem definitions for IBM ISM devices and clients. Important symbols: limits `MAX_CLIENTS`/`ISM_NR_DMBS`, `struct ism_dev`, `struct ism_event`, `struct ism_client`, registration APIs, per-client private-data helpers, and `ism_get_smcd_ops()`. Dependencies: workqueue/list/spinlock/PCI/DMA/bitmap infrastructure and external types like `dibs_dev`, `ism_sba`, `ism_eq`, and `smcd_ops`. Risks/study notes: the device struct mixes multiple locks, DMA-backed resources, subscriber tables, and per-client private state; the fixed client-count limit is explicit and should be treated as a hard internal capacity.
