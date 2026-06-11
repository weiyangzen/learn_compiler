# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.c

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_devio_spi.c`
Implements the register-I/O backend over the driver’s abstract `cxd2880_spi` interface. `cxd2880_io_spi_read_reg` and `...write_reg` encode protocol opcodes differently for `CXD2880_IO_TGT_SYS` vs `..._DMD`, enforce 8-bit subaddress windows, and chunk reads/writes; writes are capped by `BURST_WRITE_MAX` at 128 bytes. `cxd2880_io_spi_create` wires these callbacks into a `struct cxd2880_io`. Risks: strict address/size assumptions, protocol magic values (`0x0a/0x0b/0x0e/0x0f`), and an asymmetry where writes reject sizes over 128 even though the loop supports chunking logic.
