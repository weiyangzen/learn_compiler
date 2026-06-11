# Research: sources/bpf-next/drivers/misc/smpro-misc.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/smpro-misc.c`
- Purpose: small SMpro sysfs helper exposing boot-progress state and SoC power limit control.
- Important symbols: boot-stage registers (`BOOTSTAGE`, `BOOTSTAGE_LO`, `CUR_BOOTSTAGE`, `BOOTSTAGE_HI`), writable power limit register `SOC_POWER_LIMIT`, sysfs attrs `boot_progress` and `soc_power_limit`.
- Core flow: `boot_progress_show()` reads current and reported boot stages, optionally nudges firmware to advance reporting, and emits a 3-word hex blob; `soc_power_limit` is a simple regmap read/write integer attribute.
- Dependencies: parent-provided `regmap`, platform driver, sysfs groups.
- Integration role: complements the error-monitor driver with generic operational state rather than RAS records.
- Risks: `boot_progress_show()` returns `-EINVAL` when firmware reports a future boot stage relative to `CUR_BOOTSTAGE`; userspace must handle that as a transient state. `soc_power_limit_store()` accepts any parsed unsigned long and performs no visible range validation.
- Study notes: the interesting part is the firmware handshake in `boot_progress_show()`: if `boot_stage < cur_stage`, the driver writes back to `BOOTSTAGE` so firmware reports the next stage on a later read.
