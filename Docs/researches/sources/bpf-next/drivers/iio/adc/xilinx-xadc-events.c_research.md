# Research: sources/bpf-next/drivers/iio/adc/xilinx-xadc-events.c

Source group: `group-001938-ae628ffcd70a`
Grouped report: `Docs/researches/groups/group-001938-ae628ffcd70a_research.md`

## `sources/bpf-next/drivers/iio/adc/xilinx-xadc-events.c`
- Purpose: shared XADC threshold-event mapping and sysfs event configuration/value handling.
- Important symbols/config: `xadc_event_to_channel()`, `xadc_get_threshold_offset()`, and `xadc_get_alarm_mask()` encode the translation between hardware threshold/alarm indices and IIO channels/events. `xadc_write_event_value()` also maintains derived temperature hysteresis registers.
- Dependencies: shared `struct xadc` from the local header, IIO event API, low-level register access callbacks from the core driver.
- Integration role: isolates alarm/threshold policy from the bus/transport code so both Zynq and AXI variants reuse one event implementation.
- Risks: mapping is index-based against the channel template layout, so channel ordering changes in the core must stay compatible; temperature hysteresis is stored relative in software but programmed as an absolute lower threshold in hardware.
- Study notes: this file explains why alarm bit ordering must be transformed differently in Zynq vs AXI interrupt handlers.
