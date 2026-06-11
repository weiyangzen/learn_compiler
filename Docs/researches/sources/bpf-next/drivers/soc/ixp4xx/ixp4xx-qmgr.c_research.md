# Research: sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-qmgr.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/ixp4xx/ixp4xx-qmgr.c`
- Purpose: IXP4xx Queue Manager core driver exposing queue put/get/status APIs, SRAM-backed queue allocation, and interrupt dispatch.
- Important symbols/config: global MMIO base `qmgr_regs`; queue stats helpers such as `qmgr_stat_empty()`; queue allocation via `__qmgr_request_queue()` and bitmap-managed `used_sram_bitmap`; two interrupt strategies including A0-specific handlers.
- Dependencies/integration: platform resources provide one MMIO region and two IRQs; exported APIs are consumed by higher-level IXP4xx drivers.
- Risks/study notes: driver is effectively singleton/global state. Queue allocation scans a 128-page SRAM bitmap and reserves first four pages for config. IRQ handler arrays are raw function pointers with no refcounting beyond module get/put in queue request/release, so caller teardown ordering matters.
