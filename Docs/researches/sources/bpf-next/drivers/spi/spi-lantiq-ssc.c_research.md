# Research: sources/bpf-next/drivers/spi/spi-lantiq-ssc.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-lantiq-ssc.c`
SPI host driver for Lantiq/Intel SSC blocks, with a dense register/bitfield map, variant descriptor `struct lantiq_ssc_hwcfg`, internal-CS handling through `GPOCON/FPGO`, FIFO helpers, and IRQ-driven transfer flow wired into `spi_controller` ops. Integration is via OF matches (`lantiq,*-spi`, `intel,lgm-spi`) plus an ordered workqueue that waits for `STAT.BSY` after the last FIFO IRQ; key study points are the distinct full-duplex vs RX-only paths (`rx_fifo_read_full_duplex()` vs `_half_duplex()`), while visible risks are spin/busy waits, raw `u8 *` to `u16/u32 *` casts, and legacy clock acquisition differences.
