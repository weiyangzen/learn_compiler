# Research: sources/bpf-next/drivers/i2c/muxes/i2c-mux-reg.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i2c/muxes/i2c-mux-reg.c`
- Purpose: generic I2C mux controlled by writing a single MMIO register value per channel.
- Important symbols/config: `struct regmux` wraps `i2c_mux_reg_platform_data`; `i2c_mux_reg_set()` handles 1/2/4-byte registers, endianness, and optional posted-write flush reads; `idle_in_use` enables a deselect writeback to `idle`.
- Dependencies: platform data or DT, OF address parsing, MMIO accessors, `i2c-mux` core, `linux/platform_data/i2c-mux-reg.h`.
- Integration role: DT parsing fills parent adapter ID, per-channel selector values from child `reg` properties, endianness flags, optional `idle-state`, and optionally maps the control register. Probe then creates one I2C child adapter per configured selector.
- Risks: selector writes are raw numeric values from firmware; invalid `reg_size` rejects probe; if no mapped register is available, probe falls back to platform resources, so misdescribed hardware can fail late.
- Study notes: posted-write readback is skipped for `write_only`; child adapter numbers can be offset via `base_nr`; DT code derives host endianness at compile time if explicit flags are absent.
