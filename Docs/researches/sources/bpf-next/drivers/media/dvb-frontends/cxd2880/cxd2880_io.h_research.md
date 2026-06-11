# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_io.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_io.h`
Core I/O abstraction for the demod stack. It defines target selection (`SYS` vs `DMD`), a small `reg_value` pair, and `struct cxd2880_io` with function pointers for read/write operations plus transport metadata. This is the key decoupling layer between register logic and underlying SPI transport. Study note: bank handling is not abstracted here; callers explicitly program register `0x00` as a bank selector throughout the control code.
