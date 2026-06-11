# Research: sources/bpf-next/include/linux/spi/offload/types.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/offload/types.h`
Common SPI offload type system shared by consumers and providers. It defines transfer flags, capability flags, `spi_offload_config`, `spi_offload`, trigger types/config unions, and provider callback hooks in `spi_offload_ops`. Integration role is to make offload discovery and operation controller-agnostic. Risk/study note: offload behavior is intentionally feature-bit based; consumers must not assume trigger/static-data/DMA-stream support without checking capability flags.
