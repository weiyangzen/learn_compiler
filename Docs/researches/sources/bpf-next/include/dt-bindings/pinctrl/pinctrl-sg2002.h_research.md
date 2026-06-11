# Research: sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2002.h

Source group: `group-003736-75acbfba9e93`
Grouped report: `Docs/researches/groups/group-003736-75acbfba9e93_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/pinctrl-sg2002.h`
Purpose: Sophgo SG2002 pin ID table for a smaller/sparser pin set than SG2000/CV1812H.

Important symbols/configuration: exports numeric `PIN_*` IDs for audio, SD0/SD1, UART0, eMMC, JTAG, I2C, AUX/power, ADC, USB detect, Ethernet, GPIO_RTX, MIPI RX, and a subset of MIPI TX pins. IDs are sparse and omit the coordinate encoding used by SG2000/CV1812H.

Dependencies/integration role: includes `pinctrl-cv18xx.h`, so DT users likely combine these IDs with `PINMUX`/`PINMUX2`. It is another SoC-specific front-end over the same packed mux ABI.

Risks: mixed family conventions can confuse readers: SG2000 uses `PINPOS()`, SG2002 uses raw integers. That means tooling or scripts cannot assume one ID format across all SG/CV headers. Sparse numbering again implies vendor-origin indices.

Study notes: this looks like a reduced-pin-count derivative. Compare symbol coverage against SG2000 to see which interfaces were dropped or compacted.
