# Research: sources/bpf-next/drivers/cpufreq/sa1110-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/sa1110-cpufreq.c`
- Purpose: SA1110 cpufreq driver tightly coupled to SDRAM timing reprogramming. It models SDRAM devices with `struct sdram_params`, derives controller settings into `struct sdram_info`, and uses the preexisting `sa11x0_freq_table`.
- Mechanisms: `sdram_calculate_timing()` computes `MDCNFG`, `MDREFR`, and `MDCAS[]` from the chosen SDRAM part and target CPU clock; `sa1110_target()` temporarily forces rapid refresh, then uses inline assembly in a cacheline-aligned sequence to rewrite memory-controller registers and `PPCR` while interrupts are disabled, finally restoring normal refresh.
- Risks/study notes: this is one of the most hardware-sensitive drivers here; wrong SDRAM parameters can corrupt memory. The driver supports board-specific default SDRAM names and otherwise relies on the `sdram=` module parameter.
