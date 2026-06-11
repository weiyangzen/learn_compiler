# Research: sources/bpf-next/drivers/clk/meson/sclk-div.h

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/sclk-div.h`
- Purpose/integration: Header defining `struct meson_sclk_div_data` and exporting `meson_sclk_div_ops` for regmap-backed sample dividers. The struct binds divider field, optional duty-cycle `hi` field, and cached runtime state used by `sclk-div.c`.
- Important details/risks: This is a thin ABI between SoC clock descriptions and the generic ops implementation; callers must correctly populate `parm` widths and initialize clock flags to match the hardware gating semantics. `cached_div`/`cached_duty` are implementation-critical, so external code should treat them as private state owned by the ops.
