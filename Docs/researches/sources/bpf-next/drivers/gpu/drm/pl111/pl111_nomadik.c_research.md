# Research: sources/bpf-next/drivers/gpu/drm/pl111/pl111_nomadik.c

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_nomadik.c`
- Tiny platform quirk helper for Nomadik STn8815 systems using the PL11x-compatible LCDC block.
- `pl111_nomadik_init()` looks up the PMU syscon by compatible string and clears `PMU_CTRL_LCDNDIF` so the CLCD path is selected instead of MDIF.
- Dependencies: `syscon_regmap_lookup_by_compatible()`, `regmap_update_bits()`, DRM logging.
- Integration role: optional side-effect init called from probe to fix SoC-level display muxing before normal modeset work.
- Risk/study note: silent no-op if the syscon is absent or incompatible, so platform mux problems can look like a dead display rather than a hard probe failure.
