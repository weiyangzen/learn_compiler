# Research: sources/bpf-next/drivers/spi/spi-sh.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-sh.c`

- Purpose: older SH SPI bus driver using FIFO + interrupt wakeups for TX-empty/RX-full events, with separate send and receive flows.
- Important symbols/configuration: compact register set `SPI_SH_CR1..CR5`, FIFO size `SPI_SH_FIFO_SIZE`, send/receive timeouts, runtime state in `struct spi_sh_data`.
- Core flow: `spi_sh_transfer_one_message()` clears CS, then for each transfer calls `spi_sh_send()` and/or `spi_sh_receive()`, both of which use wait queues fed by `spi_sh_irq()` setting cached CR1 status bits.
- Dependencies/integration: SPI core `transfer_one_message`, platform IRQ/MMIO resources; no DMA, clocks, or PM in this file.
- Integration role: basic legacy controller support with width-dependent register access (`IORESOURCE_MEM_8BIT` vs `IORESOURCE_MEM_32BIT`) and simple two-chipselect exposure.
- Risks: explicit call to `mesg->complete()` on error after `spi_finalize_current_message()` looks unusual and may duplicate completion behavior; lots of busy waiting and fixed timeouts; limited configurability and no per-transfer speed/mode handling beyond setup defaults.
- Study notes: this is a minimal/legacy design compared with newer Renesas drivers. The cached `ss->cr1` bits plus wait queue are the key synchronization mechanism.
