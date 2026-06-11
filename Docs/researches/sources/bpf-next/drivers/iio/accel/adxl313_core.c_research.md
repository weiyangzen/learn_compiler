# Research: sources/bpf-next/drivers/iio/accel/adxl313_core.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl313_core.c`
- Purpose: common IIO core for ADXL312/313/314 accelerometers, covering raw reads, sampling-frequency control, activity/inactivity events, FIFO-buffered capture, and IRQ handling.
- Important symbols/configuration: exported regmap access tables and `adxl31x_chip_info[]`; `adxl313_channels`; `adxl313_set_odr()`, `adxl313_set_act_inact_en()`, `adxl313_set_watermark()`, FIFO helpers, `adxl313_irq_handler()`, and `adxl313_core_probe()`.
- Dependencies/integration: uses regmap, IIO buffered/event APIs, optional interrupt lines named `"INT1"` or `"INT2"`, and devm-managed kfifo/IRQ setup. Transport drivers supply only `regmap`, chip descriptor, and an optional bus-specific setup callback.
- Visible behavior/study notes: setup optionally soft-resets, verifies IDs, forces max range/full-resolution where allowed, then enables measurement; if no IRQ line exists it falls back to `FIFO_BYPASS`, otherwise configures interrupt routing and default thresholds and enables buffered/event mode.
- Risks: `adxl313_read_mag_config()` returns `!!adxl313_is_act_inact_en(...)`, which collapses negative errors into `1`; `adxl313_set_watermark()` updates `ADXL313_REG_FIFO_CTL_MODE_MSK` with the watermark value, which looks like a mask/register mismatch; raw reads decode data as little-endian (`le16_to_cpu`) while channel scan metadata advertises `IIO_BE`, so buffered ABI endianness deserves scrutiny; IRQ discovery depends on named firmware IRQs only.
