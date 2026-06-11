# Research: sources/bpf-next/drivers/hwmon/coretemp.c

Source group: `group-001881-f6a301f7312c`
Grouped report: `Docs/researches/groups/group-001881-f6a301f7312c_research.md`

## `sources/bpf-next/drivers/hwmon/coretemp.c`
- Purpose: Intel CPU/package temperature hwmon driver using MSRs and CPU hotplug; it creates one platform device per package/die and per-core/per-package sysfs temperature groups.
- Important symbols/config: `temp_data` stores target CPU, status MSR, cached temp, and dynamically built `tempN_*` attrs; `get_tjmax()` prefers `MSR_IA32_TEMPERATURE_TARGET` but falls back to `adjust_tjmax()` heuristics/tables or module param `tjmax`; hotplug handlers `coretemp_cpu_online/offline()` create, migrate, or tear down sensor endpoints.
- Integration/risk/study notes: depends on x86 feature detection, MSR access, topology helpers, and CPUHP state management. Risks are heuristic `TjMax` fallback accuracy on older CPUs, manual per-package/core bookkeeping across hotplug and SMT sibling migration, and dynamic sysfs numbering tied to topology/core IDs.
