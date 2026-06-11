# Research: sources/bpf-next/tools/spi/spidev_fdx.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/spi/spidev_fdx.c`
- Purpose: small SPI userspace diagnostic for full-duplex reads and two-transfer messages.
- Important symbols: `do_read()`, `do_msg()`, `dumpstat()`, CLI `-m`, `-r`, `-v`.
- Dependencies: spidev ioctl ABI from `<linux/spi/spidev.h>`, standard POSIX file/ioctl APIs.
- Integration role: example/test tool for direct `/dev/spidevB.D` interaction and configuration introspection.
- Risks: fixed 32-byte buffers cap transfer size; partial reads are treated as failure; minimal validation beyond bounds clamping.
- Study notes: `do_msg()` demonstrates `SPI_IOC_MESSAGE(2)` with a 1-byte TX followed by RX transfer, which is a useful spidev pattern example.
