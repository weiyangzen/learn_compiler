# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_spi.h`
Abstract SPI transport interface used below the `io` layer. `struct cxd2880_spi` provides `read`, `write`, and `write_read` callbacks plus a `user` backpointer and flags; `enum cxd2880_spi_mode` mirrors the four standard SPI modes. Integration role is to isolate Linux `spi_device` specifics from the rest of the demod stack. Risk is low, but the presence of an unused `read` callback in this subset shows the protocol is optimized around command+read and write-only operations.
