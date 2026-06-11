# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-v3s-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-v3s-ccu.h`
Purpose: Allwinner V3s CCU binding, derived from H3 but reduced. Important symbols: core bus/module/media clocks plus explicit comment that `CLK_BUS_I2S0` and `CLK_I2S0` are “not available on V3s.” Dependencies/integration: V3s CCU provider and DTS consumers. Risks/study: reserved IDs for absent clocks preserve compatibility with related families; code must not assume every listed ID corresponds to instantiated hardware.
