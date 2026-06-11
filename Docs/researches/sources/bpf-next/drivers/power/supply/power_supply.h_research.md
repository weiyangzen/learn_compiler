# Research: sources/bpf-next/drivers/power/supply/power_supply.h

Source group: `group-003108-cc17ff852051`
Grouped report: `Docs/researches/groups/group-003108-cc17ff852051_research.md`

## `sources/bpf-next/drivers/power/supply/power_supply.h`
- Purpose: private internal header for the power-supply core, not a public driver API header.
- Important symbols: declarations for property helpers, `struct power_supply_ext_registration`, and `power_supply_for_each_extension()` which asserts `extensions_sem` is held before iterating extension registrations.
- Configuration and dependencies: wraps sysfs, LED trigger, and hwmon hooks in `#ifdef CONFIG_*` blocks and provides no-op stubs when those subsystems are disabled.
- Integration role: shared by `power_supply_core.c`, `power_supply_sysfs.c`, `power_supply_hwmon.c`, and `power_supply_leds.c` to coordinate extensions, sysfs groups, hwmon export, and LED trigger updates.
- Risks and study notes: the iteration macro is intentionally lock-sensitive; any caller that forgets to hold `extensions_sem` will trip lockdep in debug builds.
