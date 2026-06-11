# Research: sources/bpf-next/sound/soc/tegra/tegra210_adx.c

Source group: `group-004397-58ca02e8eedd`
Grouped report: `Docs/researches/groups/group-004397-58ca02e8eedd_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_adx.c`
- Purpose: ASoC driver for ADX, the 1-to-4 audio demultiplexer block. It programs CIFs, maintains a configurable byte-routing map in on-chip RAM, and exposes per-byte mixer controls.
- Important symbols/config: `tegra210_adx_write_map_ram()` pushes `map[]` and `byte_mask[]` into CFG RAM and byte-enable registers; `tegra210_adx_startup()` enforces idle state then soft-resets the block; `tegra210_adx_set_audio_cif()` validates channels/format and calls `tegra_set_cif` or `tegra264_set_cif`; `tegra210_adx_get/put_byte_map()` treat control value `256` as “disabled” via `byte_mask`.
- Dependencies/integration: Uses `regmap`, ASoC DAPM widgets/routes, CIF helpers from `tegra_cif.h`, and SoC metadata from `tegra210_adx_soc_data`. Runtime resume restores cached registers and rewrites RAM, which is essential because the mapping lives outside normal regcache coverage.
- Risks: Probe mutates the global `tegra210_adx_dais[]` template at `TEGRA_ADX_IN_DAI_ID` even though the array order is `IN_DAI, OUT_DAI(1..4)`; that index/value pairing is worth verifying carefully. Tegra264 adds only the extra controls dynamically, so understanding which controls come from `.controls` versus `component_probe()` matters during UI/debug work. The file also contains duplicated `STREAM_ROUTES`/`ADX_ROUTES` macro definitions, which is harmless here but noisy for maintenance.
- Study notes: Tegra210 defaults expose byte-map controls `0..63`; Tegra264 extends that with `64..127`, matching the larger RAM depth and channel width defined in the header.
