# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bios.c`
- Purpose: legacy VBIOS parser/executor for Nouveau; initializes `drm->vbios`, parses BIT/BMP BIOS structures, DCB/LVDS/TMDS tables, flat-panel timing data, and decides whether to execute init scripts when the adapter is not already POSTed.
- Important symbols/config: `NVInitVBIOS()`, `nouveau_bios_init()`, `parse_bit_structure()`, `parse_bmp_structure()`, `parse_dcb_table()`, `nouveau_bios_parse_lvds_table()`, `call_lvds_script()`, `run_tmds_table()`, `nouveau_bios_fp_mode()`, `nouveau_bios_embedded_edid()`. The `struct nvbios` fields populated here drive later connector/display decisions.
- Dependencies/integration: depends on `nouveau_drv.h`, `nouveau_bios.h`, register helpers (`NVRead*`, `NVWrite*`, `nvif_rd32/wr32`), encoder/display helpers (`nv04_dfp_bind_head`, `nv_write_tmds`), and `nvkm_bios`/GSP gating. `nouveau_connector.c` later consumes `fp_no_ddc`, panel mode, LVDS depth/dual-link flags, and embedded EDID.
- Risks/study notes: heavily table-layout-dependent and full of generation quirks, magic offsets, and board-specific DCB fixups; many paths return `-ENOSYS`/`-EINVAL` for unknown revisions. Good study path: BMP vs BIT parsing, LVDS script dispatch, DCB fabrication/quirks, then the final `nouveau_bios_init()` execution flow.
