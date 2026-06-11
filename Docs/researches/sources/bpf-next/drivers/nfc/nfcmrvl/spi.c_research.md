# Research: sources/bpf-next/drivers/nfc/nfcmrvl/spi.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/spi.c`
- Purpose: SPI transport for Marvell NCI devices, layered on Linux `nci_spi`.
- Important symbols: `struct nfcmrvl_spi_drv_data`, `SPI_WAIT_HANDSHAKE`, IRQ handler `nfcmrvl_spi_int_irq_thread_fn()`, send path `nfcmrvl_spi_nci_send()`, and `nfcmrvl_spi_nci_update_config()`.
- Dependencies: SPI core, `nci_spi_allocate_spi()`, `nci_spi_read()`, `nci_spi_send()`, and the common Marvell core.
- Integration role: waits for a GPIO/IRQ-based handshake before transmission, appends a dummy byte to every TX frame, and updates SPI clock from firmware config via `xfer_speed_hz`.
- Risks: `nci_spi_allocate_spi()` is not checked for failure before later use. No explicit free of `nci_spi` is visible in remove. The handshake bit lives in local `drv_data->flags`, separate from common driver flags.
- Study notes: firmware download is enabled here, so `fw_dnld.c` can retune SPI speed after helper/firmware boot stages.
