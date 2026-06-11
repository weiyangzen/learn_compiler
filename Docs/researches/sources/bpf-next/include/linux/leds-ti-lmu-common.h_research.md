# Research: sources/bpf-next/include/linux/leds-ti-lmu-common.h

Source group: `group-003770-796ebe5a8e9b`
Grouped report: `Docs/researches/groups/group-003770-796ebe5a8e9b_research.md`

## `sources/bpf-next/include/linux/leds-ti-lmu-common.h`
Common helper API for TI LMU LED drivers. It defines brightness register layout helpers (`LMU_11BIT_*`, max brightness constants), `struct ti_lmu_bank`, and shared helpers for brightness, ramp programming, and firmware-node parsing of ramp/brightness resolution.

Dependencies are regmap, delay/device/fwnode APIs, and LED/UAPI headers. Integration role is code-sharing across TI LMU drivers; risks are misprogramming split 11-bit brightness across LSB/MSB registers and inconsistent DT/fwnode properties across consumers.
