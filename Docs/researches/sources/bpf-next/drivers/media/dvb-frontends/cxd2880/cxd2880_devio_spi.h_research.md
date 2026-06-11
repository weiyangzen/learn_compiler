# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.h`
Header for the SPI-backed `cxd2880_io` constructor. It ties together `cxd2880_common.h`, `cxd2880_io.h`, `cxd2880_spi.h`, and `cxd2880_tnrdmd.h`, then exposes `cxd2880_io_spi_create`. Integration role is adapter-layer glue between transport and register abstraction. Study note: the dependency on `cxd2880_tnrdmd.h` is heavier than the prototype itself needs, suggesting compile-time coupling rather than a minimal interface boundary.
