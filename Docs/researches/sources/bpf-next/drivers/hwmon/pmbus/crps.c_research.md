# Research: sources/bpf-next/drivers/hwmon/pmbus/crps.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/crps.c`
Purpose: PMBus driver for Intel Common Redundant Power Supply model `03NK260`.

- Important symbols: `crps_info` exposes standard VIN/VOUT/IIN/IOUT/TEMP/FAN capabilities; probe verifies `PMBUS_MFR_MODEL == "03NK260"` before calling `pmbus_do_probe()`.
- Dependencies: PMBus core, OF matching, SMBus block reads.
- Integration role: simple identity-gated PMBus hwmon registration.
- Risks: only model string is checked; `crps_id` uses `intel_crps185` but probe accepts only one exact MFR model value.
- Study notes: very small driver; almost all behavior is delegated to the PMBus core.
