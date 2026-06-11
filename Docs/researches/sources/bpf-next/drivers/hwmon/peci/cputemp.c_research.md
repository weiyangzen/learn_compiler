# Research: sources/bpf-next/drivers/hwmon/peci/cputemp.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/peci/cputemp.c`
Purpose: auxiliary `hwmon` PECI client exposing CPU package/core thermal data, including Die, DTS margin, Tcontrol, Tthrottle, Tjmax, and per-core temperatures.

- Important symbols: `struct peci_cputemp`; `update_temp_target()` reads `PECI_PCS_TEMP_TARGET`; `get_die_temp()`, `get_dts()`, `get_core_temp()` compute cached values; `init_core_mask()` resolves core presence from platform-specific PCI config; `peci_cputemp_ids[]` binds CPU-family-specific `struct cpu_info`.
- Configuration/dependencies: depends on auxiliary bus, `peci`, `peci-cpu`, hwmon core registration with `hwmon_chip_info`, bitmaps, per-family PCI/MMIO access helpers.
- Integration role: attaches to auxiliary devices published by the PECI CPU layer using names like `peci_cpu.cputemp.icx`; exposes channels dynamically through `is_visible()` using `core_mask`.
- Risks: core discovery failure is silently downgraded to “base sensors only”; different thermal-margin formats are family-specific and encoded via function pointer; `crit_hyst_type` currently returns `tcontrol`, which is a semantic policy choice rather than a distinct register read.
- Study notes: modern hwmon style compared to old sysfs-heavy drivers: declarative channel tables, `read`/`read_string` ops, and devm-managed registration.
