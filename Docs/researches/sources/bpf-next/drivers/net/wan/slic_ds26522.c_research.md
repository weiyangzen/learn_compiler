# Research: sources/bpf-next/drivers/net/wan/slic_ds26522.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/slic_ds26522.c`
- Purpose: SPI driver that initializes a Maxim DS26522 line interface/framer for E1 mode.
- Important symbols/config: `slic_write()/slic_read()` implement bit-reversed SPI address/data format; `get_slic_product_code()` checks the chip ID; `slic_ds26522_init_configure()` performs global reset, zeroes large register ranges, and applies `ds26522_e1_spec_config()`.
- Dependencies: SPI core, register constants from the local header, bit-reversal helpers.
- Integration role: low-level board-support style initialization, not a netdevice driver by itself. Likely intended as a companion PHY/line-framer component for WAN hardware.
- Risks/study notes: `slic_ds26522_probe()` returns `ret` even when ID check fails, and `ret` is initialized to 0, so unsupported hardware may probe successfully but remain unconfigured. `g_spi` is set globally but unused in visible code. Only E1 configuration path is implemented.
