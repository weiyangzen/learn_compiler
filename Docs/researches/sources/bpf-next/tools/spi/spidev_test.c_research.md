# Research: sources/bpf-next/tools/spi/spidev_test.c

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/spi/spidev_test.c`
- Purpose: more complete SPI exerciser supporting mode flags, loopback checks, file/string payloads, throughput loops, and multi-bit bus modes.
- Important symbols: global CLI state (`mode`, `bits`, `speed`, `delay`, `word_delay`, `transfer_size`, `iterations`), `transfer()`, `parse_opts()`, `transfer_file()`, `transfer_buf()`.
- Dependencies: spidev ioctl ABI, standard libc/POSIX APIs, many SPI mode bits (`SPI_TX_QUAD`, `SPI_RX_OCTAL`, etc.).
- Integration role: primary generic SPI userspace validation tool in this subtree.
- Risks: many options are passed straight through with limited semantic validation; `random()` payload generation is not seeded here; loopback validation only occurs when `SPI_LOOP` is set.
- Study notes: good reference for how mode flags affect `spi_ioc_transfer.tx_nbits` / `rx_nbits` and when one direction buffer must be nulled.
