# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_ccb.c

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_ccb.c`
Implements firmware-facing circular command buffers: generic CCB init/fini plus KCCB/FWCCB logic. `pvr_ccb_init()` allocates uncached FW objects for control/data and seeds offsets; FW-side events are handled by `pvr_fwccb_process()` and `process_fwccb_command()` (GPU restart, freelist growth/reconstruction, stats ignore, reset-notification dump). KCCB management includes slot accounting (`pvr_kccb_capacity`, `pvr_kccb_used_slot_count_locked`), synchronous reservation with timeout, powered and unpowered send paths, return-slot waiting, idle checks, waiter wakeups, and fence-based async reservation via `pvr_kccb_fence`. Dependencies are FW object mapping, PM refs, freelist/power/dump helpers, waitqueues, dma_fence, and MTS scheduling. Risks: slot reservation accounting is delicate (`reserved_count` vs. used slots), fence waiter wakeup must match slot availability precisely, and the code relies on firmware-visible memory ordering barriers (`mb`, `wmb`) for correctness.
