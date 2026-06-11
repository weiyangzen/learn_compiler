# Research: sources/bpf-next/include/linux/spi/spi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/spi.h`
Primary kernel SPI core header defining the controller/device/message/transfer model, driver registration API, statistics, synchronous/asynchronous helpers, board-info registration, and many controller hooks. Critical structures are `spi_device`, `spi_driver`, `spi_controller`, `spi_transfer`, and `spi_message`; the header also exposes offload and SPI-mem integration points, queueing/pump state, DMA helpers, chip-select plumbing, and convenience wrappers like `spi_write`, `spi_read`, and `spi_w8r*`. Integration role is the central contract between SPI core, controller drivers, and protocol drivers. Main risks are lifecycle and concurrency complexity: message ownership, queue fast paths, DMA mapping, chip-select timing, target mode, multi-lane flags, and transfer completion contracts are all encoded here, so controller implementations must precisely honor callback return semantics and finalize APIs.
