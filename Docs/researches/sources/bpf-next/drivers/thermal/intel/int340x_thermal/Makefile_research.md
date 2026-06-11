# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/Makefile

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/Makefile`
- Purpose: build composition for the INT340x directory.
- Key symbols/config: common zone helper, participant drivers (`int3400`..`int3406`), processor thermal PCI/MMIO helpers, mailbox/RFIM/workload/power-floor/PTC, and relationship parser.
- Dependencies/integration: `processor_thermal_rapl.o` is conditional on `PROC_THERMAL_MMIO_RAPL`; `acpi_thermal_rel.o` can be built independently under `ACPI_THERMAL_REL`.
- Risks/study notes: the file shows the processor thermal stack is spread across multiple small feature modules rather than a monolith.
