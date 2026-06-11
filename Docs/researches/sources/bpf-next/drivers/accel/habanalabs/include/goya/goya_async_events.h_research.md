# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_async_events.h

Source group: `group-001012-28ad89a43956`
Grouped report: `Docs/researches/groups/group-001012-28ad89a43956_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/goya_async_events.h`
Defines `enum goya_async_event_id`, a dense map from named hardware async events to numeric IDs: PCIe, ECC/parity, SRAM banks, per-TPC decoder/BMON/kernel errors, MMU, DMA, DDR, thermal/power, queue managers, command queues, and control events like reset/halt. Dependencies are pure C enum consumers; integration-wise this is the symbolic bridge between firmware/hardware event packets and driver-side dispatch/logging. Risks/study notes: the IDs are sparse and hardware-facing, so numeric stability matters; the terminal `GOYA_ASYNC_EVENT_ID_SIZE` is enum-count-based, not explicitly tied to `LAST_VALID_ID`.
