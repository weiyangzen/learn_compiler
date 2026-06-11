# Research: sources/bpf-next/include/linux/spi/xilinx_spi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/xilinx_spi.h`
Platform-data header for the Xilinx SPI driver. `struct xspi_platform_data` supports static child-device enumeration, chip-select count, bits-per-word, and a `force_irq` flag that appears to force QSPI transaction requirements. Integration role is controller and child-device setup from platform code. Study note: `force_irq` is the only nontrivial policy bit and likely changes transfer/interrupt handling expectations outside this header.
