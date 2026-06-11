# Research: sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_eseries.c

Source group: `group-001210-5e3b6f1bbdf1`
Grouped report: `Docs/researches/groups/group-001210-5e3b6f1bbdf1_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_eseries.c`
- Purpose: family register-encoding table for E-series DAQ-STC routing.
- Important symbols:
  - `ni_eseries_route_values` with `.family = "ni_eseries"`.
  - Uses named constants like `NI_PFI_OUTPUT_AI_START1`, `NI_RTSI_OUTPUT_RTSI_OSC`, which tie the table to chip-specific encodings.
  - File-level note: `TRIGGER_LINE(6)` is generally not connected to `RTSI(6)` on E-series.
- Visible routing shape:
  - PFI outputs are narrow, dedicated outputs for AI/AO/counter signals.
  - `TRIGGER_LINE(0..6)` are multiplexed RTSI-like backplane outputs fed by `NI_RTSI_BRD(*)`, counter signals, AI/AO triggers, and `NI_RGOUT0`.
  - `NI_RTSI_BRD(0..3)` can be driven from trigger lines and select special signals such as `PXI_Star`, `NI_AI_STOP`, or `NI_AI_SampleClock`.
  - Many acquisition/control destinations (`NI_CtrSource`, `NI_AI_*Timebase`, `NI_AI_ReferenceTrigger`, `NI_AO_PauseTrigger`, etc.) are present only as `U(...)`.
- Dependencies: `../ni_route_values.h`, `all.h`, route/board constants from shared NI headers.
- Integration role: provides the route-selector encodings for older DAQ-STC based boards and documents discrepancies between manuals and working examples.
- Risks:
  - Multiple notes call out disagreement between MHDDK examples and DAQ-STC docs, especially around AO start routing.
  - Many entries are “not currently implemented in ni modules”; runtime support may lag known hardware capability.
  - `PXI_Star` and `TRIGGER_LINE(6)` have caveats that can mislead if the table is read as universally symmetric.
- Study notes: this file is as much a hardware knowledge base as code. Comments are part of the data.
