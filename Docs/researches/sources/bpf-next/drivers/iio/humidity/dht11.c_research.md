# Research: sources/bpf-next/drivers/iio/humidity/dht11.c

Source group: `group-001946-3f8f6bf4d90a`
Grouped report: `Docs/researches/groups/group-001946-3f8f6bf4d90a_research.md`

## `sources/bpf-next/drivers/iio/humidity/dht11.c`
Purpose: bit-banged GPIO/IRQ IIO driver for DHT11/DHT22-style one-wire humidity/temperature sensors. Important symbols: edge timing constants, `struct dht11` edge capture buffer, `dht11_decode()`, `dht11_handle_irq()`, and `dht11_read_raw()` which performs the whole transaction. Dependencies: GPIO descriptor converted to IRQ, completion wait, high-resolution timekeeping, and direct IIO processed-value reporting only. Integration role: on cache miss the driver pulls the line low for the start pulse, records both edges via IRQ, heuristically decodes pulse widths into 40 data bits, validates checksum, and caches milli-unit results for 2 seconds. Risks/study notes: decode reliability depends heavily on timer resolution (`DHT11_MIN_TIMERES`, ambiguous range warnings); IRQ is requested/freed on every read; this driver uses `IIO_CHAN_INFO_PROCESSED` but implements values in `read_raw()`.
