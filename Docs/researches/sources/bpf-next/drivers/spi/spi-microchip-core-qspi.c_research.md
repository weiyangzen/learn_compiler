# Research: sources/bpf-next/drivers/spi/spi-microchip-core-qspi.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-microchip-core-qspi.c`
Microchip coreQSPI driver that supports both SPI-mem operations (`mem_ops`, `per_op_freq`) and generic `spi_message` traffic, using a register-programmed frame engine, completion-driven IRQs, and an `op_lock` mutex. The critical study areas are `mchp_coreqspi_config_op()`, dual/quad mode selection in `mchp_coreqspi_set_mode()`/`supports_op()`, and the split between `exec_op()` and generic transfer hooks; visible risks are the unexplained `udelay(750)` in `unprepare_message()`, 256-byte capped mem-op payloads, and fairly intricate assumptions about how command/address/data phases map onto hardware “frames”.
