# Research: sources/bpf-next/drivers/iio/accel/adxl380.c

Source group: `group-001921-2db786b32a6d`
Grouped report: `Docs/researches/groups/group-001921-2db786b32a6d_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl380.c`
- Large core driver for ADXL318/319/380/382 parts, covering accel/temp channels, calibration bias, programmable ODR/range/LPF/HPF, activity/inactivity, tap gestures, FIFO buffering, IRQ routing, and exported `adxl380_probe()`.
- Important symbols/config: `struct adxl380_chip_info` binds per-part scale tables, ODR tables, temperature offsets, low-power capability, and the `iio_info` to expose; `struct adxl380_state` caches thresholds/tap timings/filter lookup tables/IRQ map; low-power motion detection is coupled to ODR selection in `adxl380_set_measure_en()`.
- Integration role: `adxl380_setup()` validates chip identity using several registers, resets the part, enables channels, configures FIFO mode and act/inact axes, resolves firmware-named IRQs (`INT0`/`INT1`), precomputes LPF/HPF availability tables, and enters measurement mode; buffered capture uses kfifo plus a threaded IRQ handler.
- Risks/study notes: tap configuration stores only one active tap axis globally (`tap_axis_en`), so enabling tap events on different axes overwrites prior selection; many setters transition through standby with no rollback if a trailing write fails; feature exposure differs by part because `adxl318_info` omits event callbacks even though the common file contains the event logic.
