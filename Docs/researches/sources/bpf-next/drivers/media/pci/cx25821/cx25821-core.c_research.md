# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-core.c

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-core.c`
Purpose: main PCI/V4L2 bridge driver for CX25821, covering device setup/teardown, register initialization, SRAM channel definitions, RISC program construction, IRQ dispatch, and video/I2C subsystem registration. Important symbols: exported `cx25821_sram_channels[]`, `cx25821_registers_init`, `cx25821_sram_channel_setup[_audio]`, `cx25821_risc_buffer`, `cx25821_risc_databuffer_audio`, `cx25821_initdev/finidev`, PCI ID table/driver. Dependencies/integration: ties together MMIO (`cx_read/cx_write`), Medusa init, V4L2 device registration, custom I2C, video registration, ALSA shared data structures, and coherent DMA allocation for RISC microcode. Risks: several values are hard-coded magic PLL/register constants; `dev->board` is forced to `1`; resource cleanup is manual and spread across multiple failure labels; RISC builders assume scatterlist integrity and use `BUG_ON`; IRQ handling only looks at video channel bits, leaving non-video interrupts to other code paths. Study notes: this is the architectural center of the cx25821 subset; understand the SRAM channel table first, then the initialization path, then the RISC builders.
