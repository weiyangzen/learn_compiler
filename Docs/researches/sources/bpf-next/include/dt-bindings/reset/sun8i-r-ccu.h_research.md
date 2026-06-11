# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-r-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-r-ccu.h`
Purpose: Generic sun8i R-CCU reset IDs for APB0 peripherals like IR, timer, RSB, UART, and I2C. Important symbols are a tiny set of `RST_APB0_*` constants, with comment-noted reservation of ID 4 on A31. Dependencies/integration: always-on/R-domain reset provider. Risks/study notes: the reserved slot documents ABI/hardware history and should not be repurposed casually.
