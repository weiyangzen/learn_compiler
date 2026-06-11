# Research: sources/bpf-next/drivers/iio/adc/rzt2h_adc.c

Source group: `group-001935-28a9461edaa5`
Grouped report: `Docs/researches/groups/group-001935-28a9461edaa5_research.md`

## `sources/bpf-next/drivers/iio/adc/rzt2h_adc.c`
- Purpose: Renesas RZ/T2H / RZ/N2H ADC direct-read driver with per-resume calibration.
- Important symbols/config: `rzt2h_adc_read_single()` selects exactly one bit in `ADANSA0`, starts a single conversion via `ADCSR`, waits for IRQ completion, then reads `ADDR(ch)`. Scale is fixed to `1800 / 2^12`.
- Dependencies/integration: platform MMIO, named IRQ `"adi"`, runtime PM autosuspend, and calibration via `ADCALCTL` during runtime resume.
- Risks: `max_channels` is computed in `rzt2h_adc_parse_properties()` but never used for validation or hardware programming. Calibration runs on every runtime resume, which is simple but may add latency and assumes the hardware tolerates repeated recalibration.
- Study notes: channel discovery again relies on `devm_iio_adc_device_alloc_chaninfo_se()`, so DT child selection determines the exported subset out of 16 possible channels.
