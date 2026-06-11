# Research: sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-spi.c

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/vitesse-vsc73xx-spi.c`
- Purpose: SPI transport for VSC73xx. It implements the chip’s SPI framing for 32-bit register reads/writes, serializes bus access with a mutex, and then reuses the shared core probe/remove/shutdown path.
- Important symbols: `struct vsc73xx_spi`, `vsc73xx_make_addr()`, `vsc73xx_spi_read/write()`, probe/remove/shutdown functions, OF and SPI ID tables.
- Dependencies/integration: depends on Linux SPI message/transfer APIs and the common `vsc73xx_probe()` core.
- Risks: read/write paths assume fixed big-endian 32-bit payload encoding and do not retry partial/failed transfers. All SPI traffic is globally serialized by one mutex.
- Study notes: compared with the platform driver, this file shows the second transport implementation of the same `vsc73xx_ops` abstraction.
