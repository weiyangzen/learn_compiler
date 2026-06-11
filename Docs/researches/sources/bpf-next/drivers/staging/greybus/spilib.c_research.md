# Research: sources/bpf-next/drivers/staging/greybus/spilib.c

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/spilib.c`
- Purpose: Greybus SPI transport library that exposes a Greybus-backed SPI master/controller to Linux SPI core.
- Key symbols: `struct gb_spilib` tracks controller capabilities and fragmented message state; `gb_spi_operation_create()` packs one or more `spi_transfer`s into a Greybus transfer operation; `gb_spi_transfer_one_message()` loops until a whole `spi_message` is sent/decoded; `gb_spi_get_master_config()` / `gb_spi_setup_device()` discover controller and child-device configuration from the remote side.
- Dependencies/integration: depends on Greybus SPI protocol types and Linux SPI core (`spi_alloc_host`, `spi_register_controller`, `spi_new_device`, `spi_finalize_current_message`); `gb_connection_set_data()` stores the `spi_controller` for later teardown.
- Risks/study notes: fragmentation logic is subtle, especially mixed tx/rx partial transfers and `GB_SPI_XFER_INPROGRESS`; timeout is derived per transfer length/speed; `gb_spi_setup_device()` may instantiate `spidev`, `spi-nor`, or a modalias provided by firmware, so remote configuration directly affects child device creation.
