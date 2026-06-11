# Research: sources/bpf-next/drivers/opp/cpu.c

Source group: `group-002941-230897087934`
Grouped report: `Docs/researches/groups/group-002941-230897087934_research.md`

## `sources/bpf-next/drivers/opp/cpu.c`
Purpose: CPU-focused helpers on top of the generic OPP core, mainly cpufreq table generation and CPU-sharing bookkeeping.

Important symbols/configuration:
- Under `CONFIG_CPU_FREQ`, `dev_pm_opp_init_cpufreq_table()` walks available OPPs via repeated `dev_pm_opp_find_freq_ceil()` and builds a `cpufreq_frequency_table`, marking turbo OPPs with `CPUFREQ_BOOST_FREQ`.
- `dev_pm_opp_free_cpufreq_table()` frees that allocation.
- CPU sharing helpers:
  - `dev_pm_opp_set_sharing_cpus()` attaches additional CPU devices to an existing table with `_add_opp_dev()` and marks `shared_opp = OPP_TABLE_ACCESS_SHARED`.
  - `dev_pm_opp_get_sharing_cpus()` reconstructs the sharing mask from `opp_table->dev_list`.
  - `dev_pm_opp_cpumask_remove_table()` removes OPP tables for all CPUs in a mask.

Dependencies:
- CPU device model (`get_cpu_device()`), cpufreq table format, core OPP internals from `opp.h`.

Integration role:
- Bridges generic OPP data into cpufreq-consumable form and supports the common case where multiple CPUs share one voltage/frequency domain.

Risks:
- `dev_pm_opp_init_cpufreq_table()` assumes iterating `find_freq_ceil()` with monotonically increasing `rate` will enumerate all OPPs in order; correctness relies on core sort/order semantics.
- `dev_pm_opp_set_sharing_cpus()` logs and continues on per-CPU failures, so sharing can become partial.
- CPU identity uses `dev->id`; that assumption matters for `cpumask_set_cpu()` correctness.

Study notes:
- This file is thin; most behavior is delegated to `core.c`.
- For shared-policy CPUfreq drivers, `dev_pm_opp_set_sharing_cpus()` is the key hook.
