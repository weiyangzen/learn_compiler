# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device.h

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device.h`
- Purpose: shared definitions for the Intel processor thermal stack.
- Key symbols/config: PCI IDs for supported CPUs/SoCs, `struct power_config`, `struct proc_thermal_device`, feature-bit masks like `PROC_THERMAL_FEATURE_RAPL/PTC/WT_HINT/...`, and prototypes for helper modules.
- Dependencies/integration: ties together ACPI thermal zone helpers, Intel RAPL types, PCI/MMIO feature modules, workload mailbox constants, and interrupt status offsets.
- Risks/study notes: this header is the contract joining many split implementation files; feature-bit combinations in PCI ID tables determine which optional modules come alive.
