# Research: sources/bpf-next/drivers/iio/adc/da9150-gpadc.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/da9150-gpadc.c`
Purpose: Dialog DA9150 GPADC driver for charger-/PMIC-related channels, reading one conversion at a time through device registers and an IRQ-backed completion.

Important symbols/configuration:
- `enum da9150_gpadc_hw_channel` maps the PMIC’s low/high register pair encoding; exported IIO channels use a cleaner logical enum.
- `da9150_gpadc_read_adc()` writes `DA9150_GPADC_MAN` to enable a manual measurement on one muxed channel, waits up to 5 ms for IRQ completion, then reads `DA9150_GPADC_RES_A/B`.
- Some channels return processed physical units directly: GPIO/VSYS/VBUS voltages and IBUS current. Others expose raw/scale/offset pairs (`VBAT`, junction temperatures).

Dependencies and integration:
- Built atop the DA9150 MFD API (`da9150_reg_write`, `da9150_bulk_read`) and a named IRQ `"GPADC"`.
- Registers IIO consumer maps used by the DA9150 charger driver.
- Direct-mode only; serialization is via a mutex plus completion.

Risks:
- `wait_for_completion_timeout()` return value is ignored; timeout is inferred only from the later `RUN_MASK` check, so spurious slow-completion cases depend on device status rather than completion result.
- Processed-vs-raw IIO semantics are mixed per channel; consumers need to inspect channel capabilities carefully.
- No explicit error handling is shown for MFD register access failures in `da9150_gpadc_read_adc()`.

Study notes:
- Small, straightforward file; the key design choice is using `IIO_CHAN_INFO_PROCESSED` for already-converted electrical units on several channels.
- The dual enums are worth tracking: exported logical channel IDs differ from raw hardware selector IDs.
