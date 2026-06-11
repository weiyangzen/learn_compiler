# Research: sources/bpf-next/drivers/cpufreq/qoriq-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/qoriq-cpufreq.c`
- Purpose: Freescale/NXP QorIQ cpufreq driver that changes CPU rate by switching the CPU clock’s parent among preconfigured parent clocks. Per-policy state is `struct cpu_data` with parent clock array and generated freq table.
- Mechanisms: init inspects the CPU clock’s parents, builds a table from each parent’s rate, removes duplicates (`freq_table_redup()`), sorts descending (`freq_table_sort()`), derives related CPUs sharing the same clock (`set_affected_cpus()`), and estimates transition latency from bus frequency. Target simply sets `policy->clk`’s parent to the selected parent clock.
- Risks/study notes: behavior depends heavily on the clock tree exposing useful alternate parents; there is no voltage handling. The blacklist against specific clockgen compatibles is an important integration constraint tied to erratum A-008083.
