# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3403_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3403_thermal.c`
- Purpose: ACPI participant driver that can act either as a thermal sensor zone or as a cooling device (charger/battery types) depending on firmware-reported type.
- Key symbols: sensor path uses `int340x_thermal_zone_add()` plus notify updates; cooling path uses ACPI `PPSS` to size states, `PPPC` to read current limit, `SPPC` to set current limit.
- Dependencies/integration: ACPI `_TMP` / `PTYP` type detection, shared INT340x zone helper, thermal cooling device registration.
- Risks/study notes: behavior is firmware-shape dependent; cdev path has no notification support yet (`TODO` comment); unsupported participant types fail probe.
