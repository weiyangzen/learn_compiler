# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_spi.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/bus_spi.c`
- Purpose: SPI transport backend: probe/remove, IRQ hooks, wakeup, reset GPIO use, and endian/word-order adapted SPI transfers.
- Important symbols: `SET_READ/SET_WRITE`, `struct wfx_spi_priv`, `wfx_spi_copy_from_io()/copy_to_io()`, `need_swab` logic for 8-bit and big-endian hosts, reset GPIO pulsing in probe, and SPI/OF ID tables.
- Integration/risk/study notes: the byte-order comments are crucial; this backend compensates for chip register ordering and SPI controller word size. Risks include in-place byte swapping of transmit buffers, const-cast on `sdio_memcpy_toio` equivalent logic, and dependence on correct SPI controller configuration. Study after `bus.h` and `hwio.c`.
