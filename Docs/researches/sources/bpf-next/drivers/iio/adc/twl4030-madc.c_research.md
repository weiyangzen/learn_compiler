# Research: sources/bpf-next/drivers/iio/adc/twl4030-madc.c

Source group: `group-001937-53209c6620f2`
Grouped report: `Docs/researches/groups/group-001937-53209c6620f2_research.md`

## `sources/bpf-next/drivers/iio/adc/twl4030-madc.c`
- Purpose: platform IIO driver for the TWL4030 MADC block, exposing raw/averaged/processed conversions for 16 analog channels with some channel-specific engineering conversions.
- Important symbols/config: `twl4030_madc_request` is the internal conversion request packet; conversion methods (`RT`, `SW1`, `SW2`) map to different register sets; processed conversions use per-channel divider ratios plus special battery-temperature and battery-current helper formulas.
- Data/control flow: `twl4030_madc_read()` creates a synchronous SW1/SW2 request and calls `twl4030_madc_conversion()`; that function writes channel selection and optional averaging masks, starts conversion, waits for EOC via register polling, and reads channel results from the method-specific base address.
- Dependencies/integration: heavily dependent on TWL MFD I2C accessors and charger/USB companion registers, optional platform data or DT for IRQ-line selection, plus a `vusb3v1` regulator needed for MADC[3:6] biasing.
- Risks: the file keeps a global singleton pointer `twl4030_madc`, so the implementation is not multi-instance-safe; threaded IRQ support exists, but the visible IIO read path uses polling rather than IRQ-completion requests; processed-unit conversions are board/PMIC-specific and not generic voltage scaling.
- Study notes: this is effectively a PMIC ADC service driver; several channels are interpreted as temperature/current via auxiliary PMIC registers, so “processed” values are semantic conversions rather than simple scale/offset application.
