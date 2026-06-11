# Research: sources/bpf-next/drivers/iio/adc/ad_sigma_delta.c

Source group: `group-001929-ad60d43b428c`
Grouped report: `Docs/researches/groups/group-001929-ad60d43b428c_research.md`

## `sources/bpf-next/drivers/iio/adc/ad_sigma_delta.c`
- Purpose: shared support library for ADI sigma-delta ADC drivers, not a standalone device driver; it centralizes register I/O, reset, calibration, single-shot conversion, IRQ/trigger handling, and optional SPI offload support.
- Important symbols: `ad_sd_write_reg()`, `ad_sd_read_reg()`, `ad_sd_reset()`, `ad_sd_calibrate()`, `ad_sigma_delta_single_conversion()`, and `devm_ad_sd_setup_buffer_and_trigger()` are the exported core APIs; `sigma_delta->info` supplies device-specific callbacks/flags such as addressing, reset clocks, slot count, IRQ mode, and offload support.
- Configuration/internals: communication-register low bits may encode channel selection (`ad_sd_set_comm()`); the helper can operate with explicit register addresses or raw data-only devices; buffered mode supports one-slot or sequencer-style multi-slot devices, with optional appended status bytes for channel resynchronization.
- Integration role: child drivers call `ad_sd_init()` first, then use the exported helpers from their own IIO callbacks; this file also owns the IRQ line, internal IIO trigger allocation/validation, DMAengine-buffer setup for SPI offload, and continuous-conversion sample message optimization.
- Dependencies: SPI plus `spi_bus_lock`, GPIO-based RDY handling, completions/spinlocks, IIO triggered buffer and DMAengine buffer infrastructure, and SPI offload trigger/DMA APIs.
- Risks/study notes: multi-slot continuous capture depends on driver-specific `update_scan_mode()` and `disable_all()` support; desync recovery is strongest when the device appends channel status, otherwise the helper assumes sequencing remains aligned; `ad_sigma_delta_clear_pending_event()` intentionally uses a heuristic “clock out old data without reset” sequence bounded by `num_resetclks`.
