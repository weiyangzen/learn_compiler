# Research: sources/bpf-next/drivers/i2c/busses/i2c-mchp-pci1xxxx.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-mchp-pci1xxxx.c`
- Purpose: Microchip PCI1xxxx PCIe SMBus/I2C adapter driver using a buffer-master/DMA-like engine, layered interrupts, and explicit bus timing programming.
- Important symbols/config: `struct pci1xxxx_i2c` holds completion state, BAR base, frequency, and transfer flags; initialization programs many timing/control registers (`BUS_CLK_*`, `DATA_TIMING_*`, `TO_SCALING_*`); transfers are chunked through `SMBUS_MST_BUF` with max 128-byte pieces.
- Dependencies/integration: PCI driver using BAR0 MMIO, MSI/legacy IRQ via generic PCI APIs, SMBALERT wake support in suspend/resume, adapter quirks `I2C_AQ_NO_ZERO_LEN`, and fairly broad SMBus/I2C functionality advertising.
- Risks/study notes: read/write engines are complex and highly register-protocol-specific; STOP behavior depends on per-message flags and chunk boundaries; NAK paths often map to timeout-style failures, so error-code interpretation may not be very granular; system-lock acquisition (`SMB_GPR_LOCK_REG`) can affect frequency setup.
