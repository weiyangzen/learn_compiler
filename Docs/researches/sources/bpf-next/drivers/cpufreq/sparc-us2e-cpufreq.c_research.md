# Research: sources/bpf-next/drivers/cpufreq/sparc-us2e-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/sparc-us2e-cpufreq.c`
- Purpose: UltraSPARC-IIe cpufreq driver that changes ESTAR divisors and retunes memory refresh/self-refresh around those changes. Each CPU gets a tiny per-CPU frequency table in `us2e_freq_table`.
- Mechanisms: low-level helpers read/write Hummingbird registers via ASI physical-bypass access; `us2e_transition()` sequences divider changes with memory self-refresh and refresh-counter adjustments computed by `frob_mem_refresh()`. `us2e_freq_get()` and `us2e_freq_target()` execute on the target CPU with SMP callbacks.
- Risks/study notes: `us2e_freq_cpu_init()` visibly writes multiple entries into `table[2]` and then places `CPUFREQ_TABLE_END` at `table[3]`, which looks like an indexing bug that would corrupt the frequency table. The memory-refresh sequencing is also hardware-critical and should be reviewed alongside the UltraSPARC-IIe ESTAR rules.
