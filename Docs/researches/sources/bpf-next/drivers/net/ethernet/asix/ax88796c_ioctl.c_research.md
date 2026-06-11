# Research: sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/asix/ax88796c_ioctl.c`
- Purpose: ethtool, private-flag, register-dump, ioctl, and MDIO access layer for AX88796C.
- Important symbols: `ax88796c_ethtool_ops`, private flag `"SPICompression"`, `ax88796c_mdio_read()`/`ax88796c_mdio_write()`, and pause-parameter setters/getters.
- Dependencies: PHY core helpers, `read_poll_timeout()`, SPI register access macros from `ax88796c_main.h`/`ax88796c_spi.h`, and `ax88796c_no_regs_mask` from `ax88796c_main.c`.
- Integration role: bridges netdev ethtool/ioctl calls into PHY state and chip register operations, under `spi_lock` where direct chip access is needed.
- Risks/study notes: register dump blindly iterates PHY registers and does not special-case read failures; private flag changes are rejected while the interface is up, which is important because compression affects the SPI framing contract.
