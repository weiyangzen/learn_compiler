# Research: sources/bpf-next/drivers/cxl/core/trace.h

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/trace.h`
- Purpose: defines CXL trace events for RAS/AER, event logs, poison operations, and region-aware address reporting.
- Important symbols/configuration: event families include `cxl_port_aer_*`, `cxl_aer_*`, `cxl_overflow`, `cxl_generic_event`, `cxl_general_media`, `cxl_dram`, `cxl_memory_module`, `cxl_memory_sparing`, and `cxl_poison`; many `show_*` macros decode spec bitfields into readable trace strings.
- Dependencies: tracepoint API, PCI types, unaligned access helpers, CXL event structures from `cxl/event.h`-style headers, and region translation via `cxl_dpa_to_hpa()`.
- Integration role: provides the subsystem’s observability surface, especially for error triage and correlation between DPA, HPA, region UUID, and memdev identity.
- Risks: trace formatting embeds significant semantic decoding; bugs here can mislead operators even when raw data is correct; poison tracing depends on region translation succeeding and uses `ULLONG_MAX` as a sentinel for unresolved addresses.
- Study notes: the reusable `CXL_EVT_TP_*` macros are the main structure-sharing mechanism; `cxl_poison` is the most cross-subsystem event because it reaches into region translation logic.
