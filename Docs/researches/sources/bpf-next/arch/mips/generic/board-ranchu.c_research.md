# Research: sources/bpf-next/arch/mips/generic/board-ranchu.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/generic/board-ranchu.c`
Purpose: Ranchu virtual board descriptor with custom CPU counter calibration. Key symbols: `read_rtc_time()`, `ranchu_measure_hpt_freq()`, `ranchu_of_match[]`, `MIPS_MACHINE(ranchu)`. Dependencies/integration: finds the `google,goldfish-rtc` DT node, polls it for one second, and derives `mips_hpt_frequency` when the generic core asks the board to measure HPT rate. Risks/study: calibration is a busy-wait and intentionally rounds to a “stable” 10kHz multiple instead of using exact measured frequency.
