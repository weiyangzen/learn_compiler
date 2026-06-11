# Research: sources/bpf-next/drivers/iio/adc/ad7091r-base.c

Source group: `group-001926-ecca9d7209e2`
Grouped report: `Docs/researches/groups/group-001926-ecca9d7209e2_research.md`

## `sources/bpf-next/drivers/iio/adc/ad7091r-base.c`
- Purpose: shared core for AD7091R family drivers, providing single-channel command-mode reads, threshold event plumbing, optional external/internal reference handling, and common probe logic.
- Important symbols/config: `ad7091r_set_channel()` programs the active conversion bitmap and consumes one dummy conversion due to device latency; `ad7091r_read_raw()` only allows raw reads in `AD7091R_MODE_COMMAND`; event support is implemented through per-channel high/low/hysteresis registers and `ad7091r_event_handler()`.
- Dependencies/integration: chip-specific front-ends provide register transport, channel tables, and `set_mode()` behavior via `ad7091r_init_info`; the base code registers IIO events when IRQ is present and selects internal vs external reference depending on optional `vref` regulator availability.
- Risks/study notes: `ad7091r_state` has a `mutex lock`, but `ad7091r_probe()` does not initialize it in visible code even though `ad7091r_read_raw()` uses `guard(mutex)`, which is a notable runtime bug risk; disabling an event does not clear global `ALERT_EN`, it only moves thresholds to inert values, so alert logic remains globally armed by design.
