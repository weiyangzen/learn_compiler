# Research: sources/bpf-next/include/linux/energy_model.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/energy_model.h`
Scheduler/device energy model API. It defines `em_perf_state`, RCU-managed `em_perf_table`, `em_perf_domain`, registration/update callbacks (`em_data_callback`), public registration/manipulation functions, and hot-path helpers like `em_pd_get_efficient_state()` and `em_cpu_energy()`. Dependencies span cpumasks, devices, RCU, scheduler topology/cpufreq, and `CONFIG_ENERGY_MODEL`; the no-config path degrades to stubs returning `-EINVAL`/`NULL`/`0`. Integration is mainly EAS and CPU-frequency-informed scheduling, but the API also supports non-CPU devices. Risks are concurrency and arithmetic assumptions: callers must hold RCU where documented, power/cost ranges are bounded for 32-bit safety, and inefficient-state skipping changes performance-state selection semantics.
