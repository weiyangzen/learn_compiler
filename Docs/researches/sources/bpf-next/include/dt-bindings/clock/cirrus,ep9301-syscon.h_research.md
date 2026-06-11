# Research: sources/bpf-next/include/dt-bindings/clock/cirrus,ep9301-syscon.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/cirrus,ep9301-syscon.h`
Purpose: EP93xx syscon clock ID catalog. Important symbols: PLLs, core bus clocks, UART/SPI/PWM/USB, many `M2M*` and `M2P*` clocks, UART instances, ADC enable, keypad, video, and I2S clocks. Dependencies/integration: used with the EP93xx syscon/clock driver and DT consumers. Risks/study notes: one namespace mixes root clocks, peripheral clocks, and enable-style IDs like `EP93XX_CLK_ADC_EN`.
