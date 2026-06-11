# Research: sources/bpf-next/drivers/hwmon/peci/Kconfig

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/peci/Kconfig`
Purpose: Kconfig entrypoint for PECI hwmon clients.

- Important symbols/config: `SENSORS_PECI_CPUTEMP` and `SENSORS_PECI_DIMMTEMP` both `depend on PECI` and `select SENSORS_PECI` plus `PECI_CPU`; `SENSORS_PECI` is a hidden common tristate.
- Integration role: gates whether PECI auxiliary hwmon drivers are built and ensures the PECI CPU support layer is present.
- Risks: `select` can force dependencies on users; no per-platform granularity here, platform matching is deferred to runtime auxiliary IDs.
- Study notes: this subtree is structured as hwmon clients layered on top of a PECI CPU provider, not as standalone bus drivers.
