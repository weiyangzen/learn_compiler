# Research: sources/bpf-next/drivers/iio/light/adjd_s311.c

Source group: `group-001952-38da0ee56b81`
Grouped report: `Docs/researches/groups/group-001952-38da0ee56b81_research.md`

## `sources/bpf-next/drivers/iio/light/adjd_s311.c`
- Purpose: SMBus/I2C driver for the ADJD-S311 color sensor, exposing four 10-bit intensity channels (`RED/GREEN/BLUE/CLEAR`) with optional triggered-buffer capture.
- Important symbols/config: register macros for gain/integration/data, `adjd_s311_req_data()` measurement kick/poll loop, `ADJD_S311_CHANNEL()` channel macro, `read_raw`/`write_raw` handlers for raw, hardware gain, and integration time, and `adjd_s311_trigger_handler()` for buffered scans.
- Dependencies/integration/risk notes: depends on I2C SMBus helpers and IIO triggered-buffer setup. Integration is direct-mode plus buffer; there is no separate IRQ/event path. Risks visible in the code are the lack of any explicit serialization between direct reads and buffer reads, the hardcoded “4095 LSB ≈ 4 ms” integration-time interpretation from measurement rather than datasheet text, and the stated lack of calibration/offset/sleep support.
