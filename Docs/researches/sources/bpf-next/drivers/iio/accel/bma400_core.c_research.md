# Research: sources/bpf-next/drivers/iio/accel/bma400_core.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/bma400_core.c`
- Full BMA400 core driver with accel/temp/steps/activity channels, runtime-generated availability tables, generic motion events, single/double-tap events, data-ready trigger support, and threaded IRQ handling.
- Important symbols/config: `struct bma400_data` caches power mode, sample frequency, OSR, scale, event-enable state, and a DMA-aligned buffer; `bma400_genintr_info` maps IIO rising/falling events to GEN1/GEN2 hardware engines; `bma400_init_tables()` fills the exported availability arrays at runtime from datasheet formulas.
- Integration role: `bma400_init()` enables regulators, validates chip ID, forces normal mode, initializes cached ODR/OSR/scale, and configures INT1/open-drain plus filter source; `bma400_probe()` adds mount-matrix support, optional trigger+IRQ handling, triggered buffers, and final device registration.
- Risks/study notes: `bma400_read_avail()` exposes oversampling ratio as `IIO_AVAIL_RANGE` using `{0, 1, 3}`, which encodes a range that appears to include unsupported `2`; enabling generic motion events rewrites default threshold/duration registers, so previously tuned values may be overwritten; interrupt-engine overrun forcibly clears advanced interrupt configuration via `bma400_disable_adv_interrupt()`.
