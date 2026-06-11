# Research: sources/bpf-next/drivers/atm/solos-attrlist.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/atm/solos-attrlist.c`
Purpose: macro-driven source list of Solos sysfs parameter attributes. Important symbols/config: repeated `SOLOS_ATTR_RO()` and `SOLOS_ATTR_RW()` invocations define the read-only/read-write parameter set, and the file is meant to be included multiple times under different macro definitions. Dependencies/integration: `solos-pci.c` includes it once to emit `DEVICE_ATTR`s and again to build the `solos_attrs[]` array. Risks: this include-template pattern is compact but opaque, and commented-out entries can drift from firmware/driver capabilities silently. Study notes: attributes span version/state telemetry, line stats, and mutable control knobs like `HostControl`, `Retrain`, and SNR margin controls.
