# Research: sources/bpf-next/drivers/nubus/Makefile

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nubus/Makefile`
- **Purpose:** Kbuild recipe for the NuBus subsystem core.
- **Important symbols/config:** Always builds `nubus.o` and `bus.o`; conditionally adds `proc.o` under `CONFIG_PROC_FS`.
- **Dependencies:** Tied to the NuBus core implementation files and procfs availability.
- **Integration role:** Declares the minimal vs procfs-extended NuBus build composition.
- **Risks:** None at code level.
- **Study notes:** Confirms procfs support is optional and separate from bus enumeration.
