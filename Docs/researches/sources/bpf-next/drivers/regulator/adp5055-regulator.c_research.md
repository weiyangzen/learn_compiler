# Research: sources/bpf-next/drivers/regulator/adp5055-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/adp5055-regulator.c`
- I2C regulator driver for the ADP5055 with three buck channels. It uses regmap, per-regulator OF parsing callbacks, and post-registration firmware programming for global and per-channel behavior.
- Important symbols/configuration: `struct adp5055`, register/field definitions for mode, delay, DVS limits, fast transient, and power-good, plus `adp5055_of_parse_cb()` and `adp5055_parse_fw()`. Each regulator descriptor exposes voltage, active discharge, enable, mode, and ramp-delay control.
- Dependencies are I2C, regmap, regulator core, OF regulator parsing, GPIO consumer support, and bitfield helpers.
- Integration role: per-regulator OF parsing collects enable GPIOs and channel-specific properties; after registration `adp5055_parse_fw()` programs DVS limit registers, software-vs-GPIO enable mode, OCP blanking, fast transient, and power-good masking.
- Risks/quirks visible here: `adi,tset-us` is parsed after regulators are registered, but `ramp_delay_table` is chosen before that, so the property does not currently influence descriptor setup; `adi,dvs-limit-lower-microvolt` is read with `of_property_read_u32()` even though the accepted range is negative, which is suspicious; descriptors are stored in a mutable global array and patched at probe time.
- Study notes: this file mixes regulator registration with one-time device configuration programming, so understanding probe order matters.
