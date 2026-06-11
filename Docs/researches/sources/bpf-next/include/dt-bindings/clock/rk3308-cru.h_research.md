# Research: sources/bpf-next/include/dt-bindings/clock/rk3308-cru.h

Source group: `group-003727-f966b316ac32`
Grouped report: `Docs/researches/groups/group-003727-f966b316ac32_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rk3308-cru.h`
Purpose: RK3308 CRU binding with unusually audio-heavy clocking. Key symbols: many UART/I2C/PWM/timer clocks, NAND/SD/eMMC/SFC, MAC, PMU/DDR, multiple I2S/PDM/SPDIF routes and mux/src clocks, plus resets. Dependencies: none. Integration: DT can model both peripheral clocks and detailed audio clock topology. Risks/study: numerous `SRC`, `MUX`, `OUT`, TX/RX variants make this one of the more intricate Rockchip clock ABIs.
