# Research: sources/bpf-next/drivers/iio/chemical/atlas-sensor.c

Source group: `group-001939-103f541f4324`
Grouped report: `Docs/researches/groups/group-001939-103f541f4324_research.md`

## `sources/bpf-next/drivers/iio/chemical/atlas-sensor.c`
Larger regmap-based driver for Atlas OEM SM sensors (pH, EC, ORP, DO, RTD) with triggered-buffer support, runtime PM, calibration checks, and optional IRQ-driven sampling. Important symbols are `struct atlas_device`, per-sensor channel layouts with big-endian 32-bit scan fields, `atlas_buffer_setup_ops`, and calibration audit helpers that log missing calibration points at probe. Integration role is a reusable family driver spanning direct reads and buffered reads; risks are medium due to mixed runtime-PM/trigger/IRQ interactions, sensor-specific semantics packed into shared code, and dependence on external calibration state rather than enforcing it.
