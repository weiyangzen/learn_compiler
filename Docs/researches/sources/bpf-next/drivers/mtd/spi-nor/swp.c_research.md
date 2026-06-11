# Research: sources/bpf-next/drivers/mtd/spi-nor/swp.c

Source group: `group-002348-3405eeec2270`
Grouped report: `Docs/researches/groups/group-002348-3405eeec2270_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/swp.c`
- Purpose: generic software write-protection implementation for SPI-NOR parts whose lock state is encoded in status-register BP/TB bits.
- Important symbols: `spi_nor_get_sr_bp_mask()` and `spi_nor_get_sr_tb_mask()` normalize vendor flag variants; `spi_nor_get_locked_range_sr()` converts SR bitfields into a locked byte range; `spi_nor_sr_lock()` and `spi_nor_sr_unlock()` compute the smallest compatible top/bottom protected region and write it back with `spi_nor_write_sr_and_check()`.
- Dependencies: depends on core flag definitions (`SNOR_F_HAS_SR_*`, `SNOR_F_HAS_LOCK`, `SNOR_F_NO_WP`) and core helpers for SR read/write plus MTD lock wrappers.
- Integration role: `spi_nor_init_default_locking_ops()` installs these SR-based locking ops as the default backend, and `spi_nor_set_mtd_locking_ops()` exposes them through `mtd->_lock/_unlock/_is_locked`.
- Risks: this backend only models classic BP/TB semantics and explicitly does not handle newer `SEC`/`CMP` schemes. It also only supports lock regions representable as powers of two from top or bottom; irregular range requests return `-EINVAL`.
- Study notes: the core abstraction is “translate SR bits <-> locked range,” then enforce monotonicity so a lock request cannot accidentally unlock other regions and vice versa.
