# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-r-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-r-ccu.h`
Purpose: generic sun8i R-domain CCU IDs. Important symbols: `CLK_AR100`, APB0 PIO/IR/TIMER/RSB/UART/I2C/TWD, plus standalone `CLK_IR`. Dependencies/integration: low-power auxiliary CCU provider. Risks/study: comment reserves value `8` for A31-specific `CLK_APB0_W1`, so sparse numbering here is intentionally cross-SoC compatible.
