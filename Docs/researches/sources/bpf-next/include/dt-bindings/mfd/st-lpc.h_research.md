# Research: sources/bpf-next/include/dt-bindings/mfd/st-lpc.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/st-lpc.h`
Purpose: shared DT/driver mode constants for ST LPC. Important symbols: `ST_LPC_MODE_RTC`, `...WDT`, `...CLKSRC`. Dependencies/integration: selects whether the LPC block is used as RTC, watchdog, or clock source. Risks/study notes: single-field mode selection with mutually exclusive meanings; wrong value changes subsystem ownership.
