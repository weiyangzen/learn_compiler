# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi_device.h`
Small wrapper header for the Linux SPI transport adapter. `struct cxd2880_spi_device` is just a `spi_device *`, and the two exported functions initialize bus parameters and populate a `struct cxd2880_spi`. This is a narrow boundary between kernel SPI plumbing and the protocol/backend layers. The `speedHz` parameter name differs from the `.c` file’s `speed_hz`, but behavior is obvious.
