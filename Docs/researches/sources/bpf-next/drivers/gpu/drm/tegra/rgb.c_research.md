# Research: sources/bpf-next/drivers/gpu/drm/tegra/rgb.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/rgb.c`
- Purpose: RGB/LVTTL output driver for DC-attached panels/bridges, with direct DC register tables for enable/disable and clock-parent handling.
- Important symbols: `rgb_enable[]` / `rgb_disable[]` register tables, `tegra_rgb_encoder_enable()/disable()/atomic_check()`, `tegra_dc_rgb_probe()/remove()/init()/exit()`.
- Dependencies/integration: uses `tegra_output`, display-controller register writes, panel-to-bridge wrapping, and clock topology involving `pll_d_out0`, optional `pll_d2_out0`, parent clock, and DC clock.
- Risks/study notes: atomic clock check has an important policy split: if parent PLL rate changes are allowed, DC runs at 2x pixel clock for finer pulse positioning; otherwise it uses divider-only matching. RGB outputs are restricted to their parent DC, unlike more flexible outputs.
