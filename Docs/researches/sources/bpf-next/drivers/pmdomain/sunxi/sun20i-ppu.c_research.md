# Research: sources/bpf-next/drivers/pmdomain/sunxi/sun20i-ppu.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/sunxi/sun20i-ppu.c`
Purpose: Allwinner PPU-based power-domain provider for D1/V853/A523-style controllers, exposing a fixed onecell domain list per compatible. Important symbols: `struct sun20i_ppu_desc`, `struct sun20i_ppu_pd`, state helpers `sun20i_ppu_pd_is_on()` and `sun20i_ppu_pd_set_power()`, probe-time domain creation in `sun20i_ppu_probe()`, and per-compatible name tables/descriptors. Dependencies/integration: platform MMIO resource, enabled clock, reset deassert, onecell genpd provider, and DT match data selecting domain count/names. Risks/study notes: the controller interface is simple but stateful: code waits for idle, writes `PD_COMMAND_REG`, polls `PD_STATUS_REG`, then clears completion by writing the status value back.
