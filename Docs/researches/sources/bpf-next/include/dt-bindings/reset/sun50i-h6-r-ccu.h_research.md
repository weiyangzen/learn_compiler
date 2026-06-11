# Research: sources/bpf-next/include/dt-bindings/reset/sun50i-h6-r-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun50i-h6-r-ccu.h`
Purpose: H6 R-CCU reset binding for timer/TWD/PWM/UART/I2C/IR/W1/RSB. Important symbols are the compact `RST_R_APB*_*` lines. Dependencies/integration: R-domain reset provider separate from main CCU. Risks/study notes: consistent with other Allwinner R-CCU headers; low complexity but easy to confuse with the main CCU due to similar peripheral names.
