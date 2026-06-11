# Research: sources/bpf-next/include/linux/device/bus.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device/bus.h`
- Purpose: bus-level driver-core API and `struct bus_type` definition.
- Important symbols/config: `struct bus_type` callbacks (`match`, `probe`, `sync_state`, PM, DMA configure/cleanup, offline/online, etc.), bus registration/rescan APIs, bus attributes, generic device match helpers, bus/device iteration, and bus notifier events.
- Dependencies/integration: used by every bus implementation and by driver-core enumeration/matching logic. Closely tied to `struct device`, `struct device_driver`, kobjects, and PM.
- Risks/study notes: `match()` may be called with or without the device lock held, which affects callback design. Bus notifiers are called with the target device pointer and often with device locking already in place, so notifier work must avoid reentrant driver-core operations.
