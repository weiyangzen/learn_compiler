# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1800b.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-cv1800b.h`
Purpose: Sophgo CV1800B pin ID definitions for DT pinctrl users.

Important symbols/configuration: defines a sparse set of numeric `PIN_*` constants for audio, SD/eMMC-lite, UART0, SPI NOR, I2C, power, SD1, USB detect, Ethernet, MIPI RX lanes, and audio input. IDs are not contiguous, implying they map to vendor pin indices rather than an internal sequential table.

Dependencies/integration role: includes `<dt-bindings/pinctrl/pinctrl-cv18xx.h>` for common `PINMUX` helpers, but this file itself only exports pin IDs. DTS code combines these IDs with mux selectors via the shared helpers.

Risks: sparse numbering means assumptions about adjacency or ranges are unsafe. Because only IDs are present here, the actual legal mux values live elsewhere; using raw numbers without the common helper macros would be brittle.

Study notes: this is a minimal SoC-specific layer over the common CV18xx encoding scheme.
