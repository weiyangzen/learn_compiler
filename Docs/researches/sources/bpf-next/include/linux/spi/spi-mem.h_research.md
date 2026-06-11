# Research: sources/bpf-next/include/linux/spi/spi-mem.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/spi-mem.h`
High-level SPI memory framework API for flash-like devices and capable controllers. It defines declarative operation builders/macros (`SPI_MEM_OP_*`), `struct spi_mem_op`, direct-mapping descriptors, controller mem-op hooks (`spi_controller_mem_ops`), controller capability bits, and the `spi_mem_driver` wrapper over `spi_driver`. Integration role is to separate memory-style transactions from generic transfer lists so QSPI/OSPI controllers can optimize or map them directly. Risks/study notes: op description is subtle across STR/DTR, bus widths, dummy cycles, and per-op frequency limits; also there is an apparent duplicate definition of `SPI_MEM_DTR_OP_RPT_ADDR`, which matters if auditing for header hygiene or macro collision behavior.
