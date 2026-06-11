# Research: sources/bpf-next/drivers/iio/adc/ti-adc081c.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-adc081c.c`
- Purpose: I2C IIO driver for TI ADC081C/101C/121C single-channel ADCs with direct reads and triggered-buffer capture.
- Important symbols/configuration: `adc081c.bits` selects effective 8/10/12-bit resolution; `adc081c_read_raw()` reads `REG_CONV_RES` via SMBus word-swapped access and right-shifts reserved LSBs; model tables provide channel arrays with scan `shift = 12 - bits`; scale comes from `vref` regulator voltage.
- Dependencies: SMBus word data support, regulator `vref`, IIO triggered-buffer helpers.
- Integration role: one-channel IIO ADC with a timestamp channel for buffered mode; model selection comes from I2C/OF/ACPI match data.
- Risks: triggered buffer handler stores the raw 16-bit register value into `scan.channel` without the same masking/shifting applied by direct reads, so buffered data format intentionally matches scan type only if consumers honor `scan_type.shift`; no explicit locking around the trigger path, relying on I2C core serialization and direct/buffer mutual exclusion.
- Study notes: the entire device family difference is encoded in `bits` and channel metadata. Compare direct-read and trigger handler paths to understand raw-buffer representation.
