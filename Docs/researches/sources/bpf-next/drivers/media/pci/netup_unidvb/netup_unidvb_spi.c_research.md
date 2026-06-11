# Research: sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_spi.c

Source group: `group-002170-5a782bb34b80`
Grouped report: `Docs/researches/groups/group-002170-5a782bb34b80_research.md`

## `sources/bpf-next/drivers/media/pci/netup_unidvb/netup_unidvb_spi.c`
- Purpose: exposes the board’s internal SPI engine as a Linux `spi_controller`, primarily to access onboard flash through an `m25p128` device/MTD partition.
- Important symbols/config: SPI control bits (`NETUP_SPI_CTRL_*`), `NETUP_SPI_TIMEOUT`, packed `netup_spi_regs`, static flash partition description (`netup_spi_flash_partitions`, `spi_flash_data`, `netup_spi_board`), and fragmenting transfer loop in `netup_spi_transfer()`.
- Dependencies/integration: depends on `netup_unidvb.h`, Linux SPI/MTD APIs, and core ISR dispatch via `netup_spi_interrupt()`. `netup_spi_init()` allocates/registers the controller and then creates a child SPI flash device.
- Risks/study notes: transfer wait uses `wait_event_timeout()` but maps all non-`SPI_STATE_DONE` outcomes to `-EIO`; the partition uses `MTD_CAP_ROM`, implying read-only exposure; `netup_spi_name` is global mutable storage reused for the partition name.
