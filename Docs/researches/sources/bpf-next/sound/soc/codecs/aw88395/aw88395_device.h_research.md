# Research: sources/bpf-next/sound/soc/codecs/aw88395/aw88395_device.h

Source group: `group-004273-8ddbf24617a2`
Grouped report: `Docs/researches/groups/group-004273-8ddbf24617a2_research.md`

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_device.h`
- Internal device API/state header: defines runtime enums for power/fw/memclk/DSP modes, DSP data widths, calibration bounds and conversion helpers, firmware filename, and the central `struct aw_device` with profile metadata, regmap/i2c handles, fade settings, CRC scratch buffer, calibration state, and volume/VMAX descriptors.
- This is the ABI between the AW88395 codec driver, the parser, and other reusers such as AW88399. Study note: `struct aw_device` is deliberately generic enough to carry parsed profile blobs plus mutable runtime state, so understanding its fields makes the `.c` files much easier to follow.
