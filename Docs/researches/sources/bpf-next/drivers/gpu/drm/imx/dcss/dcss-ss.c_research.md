# Research: sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-ss.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-ss.c`
- Purpose: configures the DCSS subsampler/sync stage (`SS`), mostly display timing and optional subsampling coefficients.
- Important symbols/config: `struct dcss_ss`; `dcss_ss_subsam_set()` writes fixed coefficients/clipping; `dcss_ss_sync_set()` converts `videomode` into display/HSYNC/VSYNC/DE windows; `RUN_EN` starts the block.
- Dependencies: ctxld/MMIO helpers and `struct videomode`.
- Integration role: companion timing block to DTG in DCSS bring-up, using the same queued-write pattern as other DCSS units.
- Risks: fixed “magic” coefficient values in `dcss_ss_subsam_set()` are unexplained here; `dcss_ss_write()` mirrors the DTG behavior where active hardware updates depend on ctxld application order.
- Study note: compare its timing math with `dcss_dtg_sync_set()` to understand how SS and DTG divide responsibility.
