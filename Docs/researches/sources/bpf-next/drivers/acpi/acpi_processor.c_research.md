# Research: sources/bpf-next/drivers/acpi/acpi_processor.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_processor.c`
- Purpose: ACPI processor enumeration, per-CPU bookkeeping, errata detection, hotplug attach/eject, early processor-control negotiation, and `_CST` idle-state parsing.
- Important symbols: per-CPU `processors`, global `errata`, `acpi_processor_get_info()`, `acpi_processor_add()`, duplicate-ID tracking helpers, `acpi_processor_init()`, early `_OSC`/`_PDC` support, and exported `acpi_processor_evaluate_cst()`.
- Dependencies/integration: central bridge between ACPI processor objects/devices and CPU core infrastructure (`acpi_map_cpu`, `arch_register_cpu`, `get_cpu_device`, `acpi_bind_one`). Also creates pseudo platform devices for `acpi-cpufreq` and `pcc-cpufreq`.
- Risks/study notes: this file mixes enumeration, policy hints, firmware quirks, and idle-state parsing. The Processor-vs-Device distinction (`Processor()` object vs `_UID`-based device) is fundamental. `_CST` parsing is defensive, but still assumes ACPICA object structure correctness once element types pass.
