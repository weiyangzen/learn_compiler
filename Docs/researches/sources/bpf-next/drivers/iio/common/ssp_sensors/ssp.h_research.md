# Research: sources/bpf-next/drivers/iio/common/ssp_sensors/ssp.h

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/common/ssp_sensors/ssp.h`
Primary internal header for Samsung SSP sensorhub support, defining protocol constants, state enums, command IDs, board metadata, and the large `struct ssp_data` shared by hub/IIO code. Important content includes AP↔SSP command opcodes, sensorhub firmware/update state enums, `struct ssp_sensorhub_info`, and prototypes like `ssp_command()`, `ssp_send_instruction()`, and `ssp_queue_ssp_refresh_task()`. Dependencies are GPIO, SPI, IIO, and a separate public `linux/iio/common/ssp_sensors.h` header. Study notes: this file is effectively the protocol map for the SSP stack; many fields in `ssp_data` are synchronization-sensitive and indicate firmware download/reset/watchdog complexity even though implementations are outside this prompt.
