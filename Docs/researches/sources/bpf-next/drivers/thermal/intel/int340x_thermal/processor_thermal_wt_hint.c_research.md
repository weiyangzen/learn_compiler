# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_hint.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_wt_hint.c`
Provides workload-type prediction hints from firmware to userspace through sysfs plus interrupt-driven notification helpers `proc_thermal_check_wt_intr()` and `proc_thermal_wt_intr_callback()`. It depends on MMIO status at `SOC_WT_RES_INT_STATUS_OFFSET`, mailbox interrupt configuration, and sysfs visibility rules keyed by PCI IDs; risks are the heavy use of module-global enable/delay flags across devices and asymmetric cleanup, since remove disables only the normal hint interrupt path, not the slow-hint path.
