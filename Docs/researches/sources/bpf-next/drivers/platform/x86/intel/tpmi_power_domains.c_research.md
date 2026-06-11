# Research: sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/tpmi_power_domains.c`
Builds CPU-to-TPMI power-domain mappings from `MSR_PM_LOGICAL_ID`, maintains per-domain `cpumask`s and a lookup hash, and exports helpers for translating between Linux CPU/package/die identifiers and P-unit domain/core numbering. Important symbols are `tpmi_cpu_info`, `tpmi_get_*()` exports, the hash table, and CPU hotplug online initialization; dependencies are CPU topology, MSR access, and supported CPU-model matching. Risks/study notes: there is no offline callback, so masks/hash entries can go stale across CPU hot-remove, and `tpmi_get_linux_cpu_number()` ignores `punit_thread_id`, returning the first matching core entry on SMT systems.
