# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-a100-r-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-a100-r-ccu.h`
Purpose: A100 R-CCU reset IDs for timer, PWM, PPU, UART/I2C, IR, and RTC domain blocks. Important symbols are `RST_R_*` entries. Dependencies/integration: separate always-on reset provider from the main CCU. Risks/study notes: small size and R-domain naming make this mostly straightforward; study alongside the main CCU when tracing suspend/resume issues.
