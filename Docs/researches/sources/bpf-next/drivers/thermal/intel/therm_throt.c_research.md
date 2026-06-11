# Research: sources/bpf-next/drivers/thermal/intel/therm_throt.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/therm_throt.c`
Central x86 thermal interrupt handling: clears MSR status bits, tracks per-CPU core/package throttle and power-limit events, exposes sysfs counters, and fans out threshold/HFI notifications to other thermal drivers. Key pieces are `struct thermal_state`, `therm_throt_process()`, `intel_thermal_interrupt()`, `intel_init_thermal()`, global callback hooks from `thermal_interrupt.h`, and the HFI hotplug integration; risks are the complexity of per-CPU delayed work/state transitions and the heuristic logging/rate-limiting logic, especially around hotplug and APIC vector masking.
