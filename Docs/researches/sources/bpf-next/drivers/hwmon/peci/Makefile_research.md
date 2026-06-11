# Research: sources/bpf-next/drivers/hwmon/peci/Makefile

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/peci/Makefile`
Purpose: build rules for PECI hwmon clients.

- Important symbols/config: `peci-cputemp-y := cputemp.o`, `peci-dimmtemp-y := dimmtemp.o`; objects are included via `CONFIG_SENSORS_PECI_CPUTEMP` and `CONFIG_SENSORS_PECI_DIMMTEMP`.
- Integration role: both modules are separate loadable hwmon clients sharing `common.h` logic but no shared compiled object.
- Risks: none visible beyond ordinary Kbuild coupling.
- Study notes: naming matches Kconfig module names directly.
