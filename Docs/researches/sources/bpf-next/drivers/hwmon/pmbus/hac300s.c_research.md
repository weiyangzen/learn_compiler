# Research: sources/bpf-next/drivers/hwmon/pmbus/hac300s.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/hac300s.c`
Purpose: PMBus driver for Hitron HAC300S PSU, compensating for lack of `PMBUS_VOUT_MODE` and noncompliant linear11 `VOUT` registers.

- Important symbols: `struct hac300s_data` stores a captured exponent; `hac300s_read_byte_data()` fakes `PMBUS_VOUT_MODE`; `hac300s_read_word_data()` strips exponent bits from VOUT-related registers so PMBus core sees only mantissas.
- Dependencies: PMBus core, SMBus byte/word ops, `PMBUS_NO_CAPABILITY` platform-data flag.
- Integration role: probe reads one real `READ_VOUT` word to discover the exponent, then registers a per-device info struct carrying that exponent.
- Risks: assumes one stable exponent applies to all VOUT and VOUT-limit registers; only VOUT path is corrected, so other noncompliance would still leak through.
- Study notes: compact example of adapting a broken PMBus implementation into the core’s expected linear16-style VOUT contract.
