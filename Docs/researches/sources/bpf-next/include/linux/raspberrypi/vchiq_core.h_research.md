# Research: sources/bpf-next/include/linux/raspberrypi/vchiq_core.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/raspberrypi/vchiq_core.h`
Main VCHIQ core contract: protocol constants, shared-memory layout, service/state structs, debug hooks, quota tracking, DMA pagelists, and the core host-side API surface. The important study targets are `struct vchiq_service`, `struct vchiq_shared_state`, `struct vchiq_slot_zero`, `struct vchiq_state`, remote-event semantics, and the many exported lifecycle/message/bulk helpers; risks are very high shared-memory/concurrency complexity and strict protocol layout sensitivity.
