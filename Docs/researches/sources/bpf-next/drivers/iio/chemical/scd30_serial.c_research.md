# Research: sources/bpf-next/drivers/iio/chemical/scd30_serial.c

Source group: `group-001940-c1dcdf4a7560`
Grouped report: `Docs/researches/groups/group-001940-c1dcdf4a7560_research.md`

## `sources/bpf-next/drivers/iio/chemical/scd30_serial.c`
Serial/serdev transport for SCD30, implementing a Modbus-like request/response framing with CRC16 and asynchronous RX completion. Main symbols are `struct scd30_serdev_priv`, `scd30_serdev_command()`, `scd30_serdev_receive_buf()`, and `scd30_serdev_probe()`; command lookup differs from I2C because serial uses different register IDs/opcodes. It depends on the shared core via `scd30_probe`, serdev APIs, firmware-provided IRQ via `fwnode_irq_get()`, and completion-based receive buffering. Study notes: `scd30_serdev_xfer()` always waits for a reply, so core commands must remain strictly request/response; buffer truncation and fixed timeout (`200ms`) are the main transport risks.
