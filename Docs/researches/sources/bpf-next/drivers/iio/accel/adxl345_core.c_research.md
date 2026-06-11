# Research: sources/bpf-next/drivers/iio/accel/adxl345_core.c

Source group: `group-001920-852054231ca8`
Grouped report: `Docs/researches/groups/group-001920-852054231ca8_research.md`

## `sources/bpf-next/drivers/iio/accel/adxl345_core.c`
- Purpose: common IIO core for ADXL345/ADXL375 accelerometers, with raw/scale/rate controls, tap and activity/inactivity events, FIFO buffering, and IRQ handling.
- Important symbols/configuration: `adxl345_state`; ODR and range tables; `adxl345_channels`; event helpers for activity/inactivity/tap; FIFO helpers; `adxl345_irq_handler()`; `adxl345_core_probe()`.
- Dependencies/integration: uses regmap, IIO direct/buffer/event APIs, optional INT1/INT2 named IRQs, and transport-provided `regmap` plus optional setup callback. Probe configures default ODR/range, resets interrupt state, validates `DEVID`, enables measurement, optionally wires buffer/IRQ support.
- Visible behavior/study notes: activity and inactivity share threshold/time plumbing; tap support is software-state-heavy, with `st->tap_*` fields used to validate interrupt enabling; SPI transports can request inter-read FIFO delay through `fifo_delay_default`.
- Risks: scale reporting uses `adxl345_fullres_range_tbl` and never references `st->info->uscale`, so the ADXL375 variant appears mis-scaled in the visible code; `adxl345_read_mag_config()` also uses `!!helper`, collapsing negative errors to success; probe writes a tap threshold but only initializes tap timing in software state, not hardware registers, so enabling tap interrupts before explicit userspace writes may rely on stale zeroed hardware timing registers.
