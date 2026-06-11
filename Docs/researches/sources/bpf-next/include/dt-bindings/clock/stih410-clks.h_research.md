# Research: sources/bpf-next/include/dt-bindings/clock/stih410-clks.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/stih410-clks.h`
Purpose: STiH410 delta on top of STiH407. Important symbols: includes `stih407-clks.h` and adds new CLOCKGEN C0/D0 outputs such as HADES and USB2 PHY clocks. Dependencies/integration: consumers inherit all STiH407 IDs plus these extensions. Risks/study: compatibility depends on preserving base numbering from the included header; only the added IDs are STiH410-specific.
