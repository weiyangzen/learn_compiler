# Research: sources/bpf-next/arch/hexagon/include/asm/time.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/time.h`
Purpose: exported timing-frequency variables and timer hooks. Key items: `pcycle_freq_mhz`, `thread_freq_mhz`, `sleep_clk_freq`, `setup_percpu_clockdev()`, `ipi_timer()`. Dependencies/integration: used by setup, delay calibration, clocksource, and SMP timer broadcast code. Risks/study: units are MHz for the first two and raw sleep-clock frequency for the third.
