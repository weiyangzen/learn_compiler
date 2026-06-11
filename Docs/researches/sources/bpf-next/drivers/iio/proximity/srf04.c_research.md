# Research: sources/bpf-next/drivers/iio/proximity/srf04.c

Source group: `group-001961-fe2450965356`
Grouped report: `Docs/researches/groups/group-001961-fe2450965356_research.md`

## `sources/bpf-next/drivers/iio/proximity/srf04.c`
- Purpose: dual-GPIO platform IIO driver for SRF04-class ultrasonic sensors, using one trigger GPIO and one echo GPIO, with optional runtime-controlled power GPIO.
- Important symbols/config: `srf04_read()` sends the trigger pulse, waits for rising/falling echo completions from a permanent IRQ, and converts the round-trip time to millimeters; `struct srf04_cfg` selects different trigger pulse widths for SRF04 vs MaxBotix LV variants.
- Dependencies/integration: matched by `"devantech,srf04"` and several `"maxbotix,mb10xx"` compatibles; depends on non-sleeping echo GPIO IRQs and optional `power` GPIO; registers a plain IIO device with raw distance and fixed 1 mm scale.
- Risks/study notes: timeout/range handling is hard-coded around 6.45 m and a fixed speed-of-sound estimate; power management is optional and uses runtime PM with a configurable `startup-time-ms`; the driver uses manual `iio_device_register()`/`unregister()` rather than devm helpers.
