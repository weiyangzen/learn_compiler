# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_rapl.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_rapl.c`
- Purpose: exposes processor thermal MMIO RAPL registers through the generic Intel RAPL/powercap infrastructure.
- Key symbols: `rpi_mmio[]` maps RAPL primitives onto MMIO masks/shifts/register classes; `rapl_mmio_default` defines package/DRAM register layout; `proc_thermal_rapl_add()` registers a powercap control type and a package-0 MMIO RAPL package.
- Dependencies/integration: Intel RAPL core (`rapl_add_package`, `rapl_find_package_domain`, `powercap_register_control_type`), MMIO base from `proc_thermal_device`.
- Risks/study notes: implementation is effectively singleton via static `rapl_mmio_priv`; only package 0 is registered here; add/remove must remain paired to avoid stale `control_type` state.
