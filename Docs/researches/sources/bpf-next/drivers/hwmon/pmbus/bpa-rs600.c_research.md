# Research: sources/bpf-next/drivers/hwmon/pmbus/bpa-rs600.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/bpa-rs600.c`
Purpose: PMBus driver for BluTek BPA/BPD-RS600 PSUs, primarily correcting broken VIN and power-limit reporting.

- Important symbols: `bpa_rs600_read_byte_data()` masks out nonexistent fan2 bits; `bpa_rs600_read_vin()` repairs a device that treats the linear11 mantissa as unsigned; `bpa_rs600_read_pin_max()` substitutes 700W for a known bogus 1640W firmware value.
- Dependencies: PMBus core, SMBus byte/word/block ops.
- Integration role: model-detecting PMBus wrapper that normalizes a noncompliant PSU enough for core hwmon exposure.
- Risks: many warning/fault limit registers are disabled as undocumented; VIN fix is heuristic based on bit 10; `bpa_rs600_info` is shared for both listed models without variant-specific divergence.
- Study notes: another strong quirk-driver example where returned PMBus data cannot be trusted verbatim.
