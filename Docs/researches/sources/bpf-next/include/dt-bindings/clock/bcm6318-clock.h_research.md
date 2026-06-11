# Research: sources/bpf-next/include/dt-bindings/clock/bcm6318-clock.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm6318-clock.h`
Purpose: BCM6318 clock/uclock IDs. Important symbols: main clocks `BCM6318_CLK_*` spanning ASB buses, CPU/DSL/SAR/PCIe, plus `BCM6318_UCLK_*` secondary “uclock” indices. Dependencies/integration: the clock driver likely exposes at least two related index spaces matching hardware blocks. Risks/study notes: sparse numbering and dual namespaces mean consumers must choose the correct API path; IDs are not sequential counts.
