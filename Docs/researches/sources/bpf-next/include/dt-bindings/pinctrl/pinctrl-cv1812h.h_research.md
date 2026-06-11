# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1812h.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1812h.h`
Purpose: Sophgo CV1812H pin-position map, using package row/column coordinates instead of small sequential integers.

Important symbols/configuration: `PINPOS(row, col)` encodes a pad as `(((row - 'A' + 1) << 8) + (col - 1))`. Every `PIN_*` macro uses physical package coordinates, covering MIPI TX/RX lanes, camera, VIVO parallel input, USB, Ethernet, audio, SD/eMMC, UART, JTAG, power/control, and I2C.

Dependencies/integration role: includes the common `pinctrl-cv18xx.h` helpers. The coordinate encoding suggests the downstream driver or tooling can derive package-relative identity directly from the macro value.

Risks: coordinate-based IDs are human-friendly for board bring-up but fragile if copied across package variants. The same constant names also appear in `pinctrl-sg2000.h`; cross-SoC reuse works only if the package map is actually identical.

Study notes: unlike `cv1800b`/`sg2002`, this file preserves package geography. That makes schematic cross-reference easier and is likely useful when tracing balls on hardware layouts.
