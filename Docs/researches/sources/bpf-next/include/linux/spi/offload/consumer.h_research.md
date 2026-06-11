# Research: sources/bpf-next/include/linux/spi/offload/consumer.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/offload/consumer.h`
Consumer-side API for the SPI offload subsystem. It lets clients acquire an offload instance (`devm_spi_offload_get`), request/enable/disable triggers, and request TX/RX DMA channels associated with streaming offload paths. Integration role is for SPI peripheral drivers that want controller-provided autonomous transfer support. Risks are capability matching and trigger validation: consumers must request offload/trigger types that the provider actually advertises.
