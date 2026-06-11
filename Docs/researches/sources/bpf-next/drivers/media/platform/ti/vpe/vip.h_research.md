# Research: sources/bpf-next/drivers/media/platform/ti/vpe/vip.h

Source group: `group-002223-6165a0a38da3`
Grouped report: `Docs/researches/groups/group-002223-6165a0a38da3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/vip.h`
- Purpose: shared ABI/header for the VIP capture driver, defining driver state objects, format metadata, stream/port/slice topology, hardware enums, and the VIP register map.
- Important symbols/configuration: `struct vip_shared`, `vip_dev`, `vip_port`, and `vip_stream` show ownership boundaries; `enum vip_csc_state` and `VIP_NOT_ASSIGNED` encode shared CSC/scaler arbitration; `VIP_MAX_ACTIVE_FMT`, `VIP_CAP_STREAMS_PER_PORT`, and `VPDMA_FIRMWARE` are key sizing/build constants.
- Dependencies/integration: includes V4L2/vb2 async-media headers plus TI local helpers `vpdma.h`, `vpdma_priv.h`, `sc.h`, and `csc.h`; register/mask definitions are consumed directly by `vip.c` for parser, CSC, scaler, interrupt, and clock programming.
- Risks/study notes: this header effectively defines the driver’s internal ABI, so structure/layout changes ripple through descriptor-building code; several fields are raw integers/flags rather than typed enums, so call sites must preserve invariants manually.
