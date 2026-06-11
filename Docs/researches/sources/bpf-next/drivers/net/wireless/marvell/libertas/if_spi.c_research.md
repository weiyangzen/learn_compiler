# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.c

Source group: `group-002825-5bdde0acdd20`
Grouped report: `Docs/researches/groups/group-002825-5bdde0acdd20_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/if_spi.c`
- Purpose: SPI transport driver, including the SPU register protocol, firmware helper/main download, interrupt-driven packet servicing, and suspend/resume handling.
- Key symbols: `if_spi_card`, `if_spi_packet`, low-level `spu_*` helpers, `spu_init()`, `if_spi_prog_helper_firmware()`, `if_spi_prog_main_firmware()`, `if_spi_c2h_cmd()`, `if_spi_c2h_data()`, `if_spi_h2c()`, and `if_spi_host_to_card_worker()`.
- Dependencies/integration: relies on `linux/spi/libertas_spi.h`, `if_spi.h`, firmware-loading helpers, and core callbacks like `lbs_add_card()`, `lbs_process_rxed_packet()`, `lbs_host_to_card_done()`, `lbs_queue_event()`, `lbs_suspend()`, and `lbs_resume()`.
- Risks/study notes: transport is highly timing-sensitive, with jiffy-based spacing, dummy-clock vs timed-delay modes, and 16-bit/even-length SPI transfer constraints; command/data transmission is serialized through a worker and software queues; PS-mode handling includes a documented workaround where TX-ready substitutes for CMD-ready.
