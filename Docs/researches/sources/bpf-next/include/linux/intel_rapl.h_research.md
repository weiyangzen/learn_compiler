# Research: sources/bpf-next/include/linux/intel_rapl.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_rapl.h`
Purpose: shared data model and helper declarations for Intel RAPL powercap support across MSR/MMIO/TPMI interfaces.  
Important symbols: enums for interface/domain/register/primitives, `struct rapl_domain`, `rapl_package`, `rapl_if_priv`, `rapl_defaults`, primitive metadata, power-limit tracking, package PMU data, and package/domain add/remove helpers.  
Dependencies/integration: bridges powercap, CPU hotplug, optional perf PMU exposure, and multiple hardware transport backends.  
Risks/study notes: this is a rich internal contract with many per-interface overrides; unit conversions and raw-register access are backend-specific, so primitive handling is easy to get wrong without following `rapl_if_priv` and `rapl_defaults`.
