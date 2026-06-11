# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2044.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2044.h`
Purpose: SG2044 pinctrl DT ABI header. Important symbols: `PINMUX(pin, mux)` packs a 16-bit pin ID plus 8-bit mux into one cell, and `PIN_*` enumerates a large SoC-wide pin namespace across SMBus, PCIe, SPI flash, eMMC/SDIO, RGMII, UART/SPI/JTAG/GPIO, boot/mode straps, clocks, reset, and test pins. Dependencies: none. Integration: DTS pin groups reference these IDs for the SG2044 pinctrl driver. Risks/study: values are ABI and the flat numbering must stay stable; special-purpose strap/test pins are mixed with normal I/O, so review consumers carefully.
