# Research: sources/bpf-next/include/linux/soc/ixp4xx/qmgr.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ixp4xx/qmgr.h`
- Purpose: Queue Manager API and register definitions for IXP4xx.
- Important symbols: queue counts/lengths, status/IRQ/watermark constants, `struct qmgr_regs`, push/pop/status APIs, IRQ registration, and queue request/release helpers.
- Dependencies/integration: raw MMIO queue manager interface with optional `DEBUG_QMGR` path that tracks queue descriptions.
- Risks/study notes: request/release must run outside IRQ context, explicitly documented. The debug and non-debug APIs differ by macro wrapping, so call sites must use `qmgr_request_queue()` rather than hardcoding the internal symbol.
