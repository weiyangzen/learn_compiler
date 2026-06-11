# Research: sources/bpf-next/drivers/iio/adc/ti-adc0832.c

Source group: `group-001936-4fbe2c521ed6`
Grouped report: `Docs/researches/groups/group-001936-4fbe2c521ed6_research.md`

## `sources/bpf-next/drivers/iio/adc/ti-adc0832.c`
- Purpose: SPI IIO driver for TI ADC0831/0832/0834/0838 8-bit ADC families, supporting single-ended and differential channels plus triggered buffering.
- Important symbols/configuration: `adc0832_adc_conversion()` builds the control word based on `mux_bits`, channel number, and differential mode; static channel tables enumerate both single-ended and differential logical channels; scale is regulator-derived with 8-bit denominator.
- Dependencies: SPI, `vref` regulator, IIO triggered buffers, mutex for serialization.
- Integration role: one driver handles four related chips selected by SPI ID/DT compatible and channel table choice.
- Risks: triggered buffer handler always pushes `sizeof(adc->data)` rather than just populated active-channel bytes, so consumers rely on scan mask/layout and the oversized buffer remaining harmless; ADC0831 special case bypasses control-word logic entirely.
- Study notes: read the command-word construction carefully; it is the main protocol-specific content here.
