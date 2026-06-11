# Research: sources/bpf-next/drivers/thermal/intel/intel_soc_dts_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_soc_dts_thermal.c`
Thin platform front-end for the IOSF SoC DTS backend on Silvermont/Bay Trail systems, optionally wiring a fixed APIC/GSI interrupt to the shared handler. It mainly calls `intel_soc_dts_iosf_init(INTEL_SOC_DTS_INTERRUPT_APIC, true, crit_offset)`, registers threaded IRQs, and falls back to polling if IRQ setup fails; risks are minimal here, but the coupling to ACPI GSI semantics and fixed interrupt number `86` is the main hardware-specific study point.
