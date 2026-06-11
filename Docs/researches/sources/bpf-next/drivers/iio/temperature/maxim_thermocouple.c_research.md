# Research: sources/bpf-next/drivers/iio/temperature/maxim_thermocouple.c

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/temperature/maxim_thermocouple.c`
- Purpose: combined SPI driver for MAX6675 and MAX31855-family thermocouple converters, with direct reads and triggered buffer support.
- Important symbols/config: chip table `maxim_thermocouple_chips[]` selects channel layout, read size, scan masks, and status bit checks; `maxim_thermocouple_read()` sign-extends fields using per-channel `scan_type.shift`; `tc_type` is derived from SPI device ID.
- Dependencies/integration: uses SPI plus IIO triggered buffer setup; MAX31855 variants share the same implementation but advertise different thermocouple types.
- Risks/study notes: the generic `max31855` device ID is explicitly deprecated and warns at probe; trigger handler pushes raw SPI frames directly into the buffer layout, so channel `scan_type` endianness is ABI-relevant; there is no locking around direct and buffered reads beyond `iio_device_claim_direct()` for raw paths.
