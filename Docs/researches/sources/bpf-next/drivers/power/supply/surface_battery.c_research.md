# Research: sources/bpf-next/drivers/power/supply/surface_battery.c

Source group: `group-003110-45086a98747f`
Grouped report: `Docs/researches/groups/group-003110-45086a98747f_research.md`

## `sources/bpf-next/drivers/power/supply/surface_battery.c`
- Battery driver for newer Microsoft Surface devices over SSAM, modeling SAM battery `_STA`/`_BIX`/`_BST`-style data structures and exposing a battery `power_supply` per SSAM battery instance (`BAT1`, `BAT2` depending on registry/device ID).
- The driver keeps cached state under `bat->lock`, refreshes dynamic state with a configurable `cache_time`, registers SSAM event notifiers for BIX/BST-related updates, and supports a writable `alarm` sysfs attribute backed by the EC trip-point command (`_BTP` equivalent).
- Integration/risk notes: property sets differ based on SAM-reported power unit (`mW` vs `mA`), and `external_power_changed()` schedules a delayed re-read to work around EC state-update lag when AC changes while battery is full. Study points are the explicit SSAM retry wrappers, instance-ID filtering in the notifier, and the “full” heuristic that falls back from `last_full_charge_cap` to `design_cap` when necessary.
