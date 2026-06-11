# Research: sources/bpf-next/drivers/cpufreq/virtual-cpufreq.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/virtual-cpufreq.c`
Purpose: paravirtual cpufreq driver for guests using a shared MMIO ABI that exposes current perf, requested perf, perf tables, and perf domains per vCPU. Important symbols: register offsets, `virt_scale_freq_tick()`, `virt_cpufreq_get_freq_info()`, `virt_cpufreq_get_sharing_cpus()`, `virt_cpufreq_target()`, `fast_switch`, and the `scale_freq_data` registration for arch topology. Integration/risk: depends on a DT node compatible with `qemu,virtual-cpufreq`, a per-CPU MMIO layout, and either explicit perf tables or a single “max perf” mode; risks are ABI mismatches, freeing `policy->freq_table` only for table-backed cases, and the naming collision between `cpufreq_virt_driver` and the platform `virt_cpufreq_driver` which is legal but easy to misread. Study note: the extra topology freq-scale source is the distinctive design point, because requested vCPU perf and host CPU frequency can diverge.
