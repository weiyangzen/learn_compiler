# Research: sources/bpf-next/drivers/net/dsa/b53/b53_spi.c

Source group: `group-002364-21e3c301999c`
Grouped report: `Docs/researches/groups/group-002364-21e3c301999c_research.md`

## `sources/bpf-next/drivers/net/dsa/b53/b53_spi.c`
- Purpose: SPI-backed B53 transport driver and register-access implementation.
- Important symbols: SPI framing helpers (`b53_spi_read_reg`, `b53_spi_clear_status`, `b53_prepare_reg_access`, `b53_spi_prepare_reg_read`), typed read/write methods in `b53_spi_ops`, and SPI probe/remove/shutdown.
- Dependencies/integration: uses `spi_write_then_read`/`spi_write`, unaligned LE helpers, and passes the transport ops to `b53_switch_alloc()/register()`. OF and `spi_device_id` tables both map chip compatibles/names to this backend.
- Risks/study notes: every access requires status clearing and page selection, so timeout handling around `SPIF`/`RACK` is critical. Data is explicitly little-endian on the wire; the read/write helpers are the place to inspect if a register appears byte-swapped.
