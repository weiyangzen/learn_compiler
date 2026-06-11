# Research: sources/bpf-next/arch/arm/include/asm/therm.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/therm.h`
Purpose: legacy NetWinder thermostat/fan IOCTL ABI and data struct. Key symbols/config: `CMD_*` numbers, fan mode constants, `struct therm { hi, lo; }`. Dependencies/integration: consumed by a board-specific thermometer driver. Risks/study notes: purely userspace-visible ABI constants.
