# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/processor_thermal_device.c`
- Purpose: shared processor thermal core for ACPI-backed Intel processor thermal devices, handling PPCC power-capability parsing, TCC sysfs, power-limit sysfs, zone creation, suspend/resume, and MMIO feature-module composition.
- Key symbols: `proc_thermal_add()/remove()` manage ACPI zone + notify + sysfs; `proc_thermal_read_ppcc()` parses power-limit capability packages; `proc_thermal_mmio_add()/remove()` layer in RAPL/PTC/RFIM/workload/power-floor/soc-slider helpers based on feature bits.
- Dependencies/integration: ACPI `PPCC`, `int340x_thermal_zone_add()`, Intel TCC namespace, optional MMIO helpers from sibling modules, powercap/RAPL and workload modules via header prototypes.
- Risks/study notes: sysfs visibility of power-floor attrs is runtime-gated by `mmio_feature_mask`; suspend stores a single global `tcc_offset_save`, not per device; MMIO add/remove ordering matters because helpers have dependencies and unwind paths.
