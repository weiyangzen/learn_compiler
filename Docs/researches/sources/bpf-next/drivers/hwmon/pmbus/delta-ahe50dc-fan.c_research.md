# Research: sources/bpf-next/drivers/hwmon/pmbus/delta-ahe50dc-fan.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/delta-ahe50dc-fan.c`
Purpose: PMBus driver for a Delta power-shelf fan control module with virtual-page temperature remapping and explicit suppression of dangerous `CLEAR_FAULTS`.

- Important symbols: `ahe50dc_fan_write_byte()` blackholes `PMBUS_CLEAR_FAULTS`; `ahe50dc_fan_read_word_data()` remaps page-1 `temp1` to vendor command `0xd0` and blocks unsupported commands; `ahe50dc_fan_info` uses direct-format coefficients and `PMBUS_PAGE_VIRTUAL`.
- Dependencies: PMBus core and platform-data quirk `PMBUS_NO_CAPABILITY`.
- Integration role: specialized PMBus wrapper for a control module rather than a full PSU.
- Risks: intentionally ignores `CLEAR_FAULTS`, which is safer for this hardware but surprising semantically; command allowlist is narrow, so future device revisions exposing more data would still be hidden.
- Study notes: notable because correctness is defined partly by *not* sending a standard PMBus command.
