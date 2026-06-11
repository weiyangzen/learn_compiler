# Research: sources/bpf-next/include/dt-bindings/clock/axg-aoclkc.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/axg-aoclkc.h`
Purpose: Always-On clock IDs for Amlogic Meson AXG AO clock controller. Important symbols: low-power peripheral gates and composites such as `CLKID_AO_REMOTE`, `AO_I2C_*`, `AO_UART*`, SAR ADC subclocks, and 32K path clocks. Dependencies/integration: consumed by AO-domain DT nodes and the AO clock driver, separate from the main AXG clock tree. Risks/study notes: numbering is compact but composite clocks expose pre/div/sel leaf IDs; consumers must distinguish gate-like endpoints from internal mux/divider nodes.
