# Research: sources/bpf-next/drivers/cpufreq/powernow-k6.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/powernow-k6.c`
- Purpose: legacy AMD K6 PowerNow! driver using I/O port + MSR programming. Key tables are `clock_ratio[]`, `index_to_register[]`, `register_to_index[]`, and `usual_frequency_table[]`; module parameters `max_multiplier` and `bus_frequency` override autodetection.
- Mechanisms: `powernow_k6_get_cpu_multiplier()` temporarily enables the PowerNow port via `MSR_K6_EPMR`, reads multiplier bits from `POWERNOW_IOPORT`, and maps them through register/index tables. `powernow_k6_set_cpu_multiplier()` disables cache, toggles the PowerNow port, and writes the requested ratio; policy setup derives available frequencies from `cpu_khz`, multiplier, and FSB.
- Risks/study notes: hardware access is extremely low-level and assumes single-CPU policy (`cpu 0` only). Frequency discovery depends on fuzzy matching against `usual_frequency_table`; unknown clocks require manual parameters, and wrong parameters can misprogram the processor.
