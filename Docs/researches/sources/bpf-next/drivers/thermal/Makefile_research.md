# Research: sources/bpf-next/drivers/thermal/Makefile

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/Makefile`
- Purpose: build composition for thermal core, governors, cooling devices, and platform-driver subdirectories.
- Important symbols/config: `thermal_sys-y`, conditional object lists for netlink/debugfs/hwmon/OF/governors/cooling drivers, and `obj-y` / `obj-$()` entries for vendor directories and standalone drivers.
- Dependencies/integration: ties Kconfig symbols to concrete object files; `thermal_sys.o` is built from multiple core units, while many platform families are always descended into via `obj-y`.
- Risks/study notes: conditional linkage here determines what framework callbacks are actually present at runtime; `CFLAGS_thermal_core.o` and `CFLAGS_gov_power_allocator.o` inject local include paths that matter for private thermal headers.
