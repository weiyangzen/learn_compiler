# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2000.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2000.h`
Purpose: Sophgo SG2000 pin-position map. It is effectively the same package-coordinate style as `cv1812h`.

Important symbols/configuration: reuses `PINPOS(row, col)` and defines the same style of `PIN_*` package-coordinate constants for MIPI, VIVO, USB, Ethernet, camera, audio, SD/eMMC, UART, JTAG, power, and I2C. The visible symbol set is nearly identical to `pinctrl-cv1812h.h`.

Dependencies/integration role: includes the common `pinctrl-cv18xx.h` helpers for mux packing. This file provides the SoC/package-specific pin namespace used in SG2000 DTS files.

Risks: apparent duplication with `cv1812h` suggests shared package pinout, but consumers should not assume interchangeability beyond what board support explicitly uses. As with other coordinate-based headers, a wrong row/column is hard to spot by inspection.

Study notes: compare against `cv1812h` when studying family relationships; the near-identity is itself a useful clue about shared packaging.
