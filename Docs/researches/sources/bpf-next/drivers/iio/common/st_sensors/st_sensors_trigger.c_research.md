# Research: sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_trigger.c

Source group: `group-001941-2d735b915b71`
Grouped report: `Docs/researches/groups/group-001941-2d735b915b71_research.md`

## `sources/bpf-next/drivers/iio/common/st_sensors/st_sensors_trigger.c`
Purpose: shared IRQ-trigger allocation and threaded interrupt handling for ST sensors. Important symbols: `st_sensors_new_samples_available()` optionally consults a status register, `st_sensors_irq_handler()` snapshots timestamp, `st_sensors_irq_thread()` polls nested triggers and handles edge-vs-level semantics, and `st_sensors_allocate_trigger()` programs IRQ polarity/open-drain sharing and registers the IIO trigger. Dependencies: regmap, IRQ trigger metadata from the kernel and from `sensor_settings->drdy_irq`, plus the write-mask helper from `st_sensors_core.h`. Integration role: makes per-chip trigger handling mostly declarative via capability tables. Risks: edge-triggered mode is rejected without a status register because missed samples are otherwise possible; open-drain/shared IRQ also depends on status-register support to disambiguate interrupts. Study notes: this file is the best place to understand why `stat_drdy`, `addr_ihl`, and `open_drain` capability fields exist in ST settings tables.
