# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/qca_7k.c`
Purpose: low-level SPI register access for QCA7000/QCA7K devices. Important symbols are `qcaspi_spi_error()`, `qcaspi_read_register()`, internal `__qcaspi_write_register()`, and `qcaspi_write_register()` with optional readback verification retries. Dependencies are SPI core types and `struct qcaspi` from `qca_spi.h`; integration role is providing the primitive control-plane operations used by the larger SPI Ethernet driver. Risks/study notes: legacy mode splits command/data into separate `spi_sync()` calls, and write verification failure returns a nonzero integer from `confirmed != value` rather than a canonical errno.
