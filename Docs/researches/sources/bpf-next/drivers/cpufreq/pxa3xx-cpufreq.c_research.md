# Research: sources/bpf-next/drivers/cpufreq/pxa3xx-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/pxa3xx-cpufreq.c`
- Purpose: cpufreq driver for PXA3xx SoCs, encoding clock tree settings per operating point in `struct pxa3xx_freq_info`. The `OP(...)` macro populates CPU/bus/memory dividers and nominal voltages for PXA300/PXA320 tables.
- Mechanisms: `setup_freqs_table()` converts those arrays into a cpufreq table; `pxa3xx_cpufreq_set()` applies the selected profile by updating ACCR-related clock fields via `pxa3xx_clk_update_accr()`, first core frequency then bus frequency, with interrupts disabled.
- Risks/study notes: this file stores voltage numbers (`vcc_core`, `vcc_sram`) but never programs regulators, so they are descriptive only in the visible code. The interesting part is the mapping between cpufreq entries and ACCR register fields.
