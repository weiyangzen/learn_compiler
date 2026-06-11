# Research: sources/bpf-next/include/dt-bindings/reset/toshiba,tmpv770x.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/toshiba,tmpv770x.h`
TMPV770x reset IDs for Ethernet clocks, PCIe, SPI/UART/I2C peripherals, audio, and VIIFBS imaging blocks. It is a compact DT binding header with a linear integer namespace likely matching controller register positions. Risk/study note: some names are clock-domain-specific (`PIETHER_2P5M`, `PIETHER_125M`) rather than whole-IP resets, so DTS consumers need hardware-level mapping care.
