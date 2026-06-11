# Research: sources/bpf-next/sound/pci/oxygen/oxygen_io.c

Source group: `group-004254-03a0d1dd7a7c`
Grouped report: `Docs/researches/groups/group-004254-03a0d1dd7a7c_research.md`

## `sources/bpf-next/sound/pci/oxygen/oxygen_io.c`
Low-level MMIO/PIO and peripheral helper layer. It wraps raw register reads/writes, maintains `saved_registers`, implements fragile AC'97 read/write retries with completion waits, SPI/I2C writes, UART reset/write, and EEPROM access. Integration is broad across the whole driver stack; the main risks are hardware-timing sensitivity, AC'97 unreliability explicitly documented in comments, and side effects from helper functions that both touch hardware and mutate saved shadow state.
