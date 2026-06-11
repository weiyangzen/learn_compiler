# Research: sources/bpf-next/drivers/hwmon/pmbus/dps920ab.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/dps920ab.c`
Purpose: PMBus driver for Delta DPS920AB PSU with debugfs exposure of manufacturer ID/model and a strict supported-command mask.

- Important symbols: `dps920ab_read_word_data()` and `write_word_data()` whitelist readable/writable commands; `struct dps920ab_data` stores validated strings for debugfs; `dps920ab_init_debugfs()` creates `mfr_id` and `mfr_model` files.
- Dependencies: PMBus core, debugfs, OF matching, SMBus block/word operations.
- Integration role: protects PMBus core from this PSU’s overly optimistic feature advertisement by only allowing datasheet-confirmed operations.
- Risks: writes are limited to `FAN_COMMAND_1`; probe hard-checks manufacturer/model string lengths (`DELTA`, `DPS-920AB` prefix), so firmware changes in branding may break binding.
- Study notes: good example of using PMBus callbacks as a capability firewall.
