# Research: sources/bpf-next/drivers/iio/adc/mxs-lradc-adc.c

Source group: `group-001933-dfc0ba2c5fd2`
Grouped report: `Docs/researches/groups/group-001933-dfc0ba2c5fd2_research.md`

## `sources/bpf-next/drivers/iio/adc/mxs-lradc-adc.c`
- Purpose: Freescale MXS LRADC driver supporting direct reads, triggered buffered capture, runtime scale switching via divide-by-two, and synthesized die temperature.
- Important symbols/config: `mxs_lradc_adc_read_single()` maps a requested channel onto virtual slot 0 and waits on IRQ/completion; `mxs_lradc_adc_read_temp()` derives temperature from channel 9 minus channel 8; `scale_avail[][]`, `is_divided`, and `write_raw()` implement selectable input range; trigger/buffer logic uses LRADC delay channel 0 and per-scan channel remapping.
- Dependencies: MXS LRADC MFD core (`struct mxs_lradc`), IRQs from parent device tree, IIO trigger/buffer APIs, STMP reset/helper macros.
- Integration role: ADC child driver layered on the broader MXS LRADC block, sharing channels with touchscreen/touchbutton functions and therefore validating scan masks against reserved hardware uses.
- Risks/study notes: raw and buffered modes are mutually exclusive by design (`iio_device_claim_direct()`); buffer setup is sensitive to channel remapping slots and reserved-channel accounting; scale sysfs availability is emitted per channel using custom attributes rather than generic IIO availability helpers.
