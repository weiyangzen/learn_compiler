# Research: sources/bpf-next/include/linux/net/intel/iidc_rdma.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/net/intel/iidc_rdma.h`
- Purpose: generic IIDC RDMA auxiliary-device interface for Intel LAN core drivers.
- Important symbols: RDMA event bitmap types, reset/protocol enums, `struct iidc_rdma_core_dev_info`, auxiliary device/driver wrapper structs, `event_handler` callback.
- Dependencies/integration: uses the auxiliary bus to expose RDMA-capable LAN devices and notify consumers about MTU/TC/reset/error events.
- Risks/study notes: `DECLARE_BITMAP(type, IIDC_RDMA_EVENT_NBITS)` suggests events may be combined, not single-valued. `iidc_priv` is an untyped escape hatch and pushes type safety to the owning driver pair.
