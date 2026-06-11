# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/fwsec.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/fwsec.c`
- Purpose: parse, patch, sign, and boot secure helper firmware (`fwsec-sb`, `fwsec-frts`) used by GSP bring-up and suspend flows.
- Important symbols: app-interface unions, `nvkm_gsp_fwsec_patch()`, `nvkm_gsp_fwsec_v2()`/`v3()` for two firmware descriptor formats, `nvkm_gsp_fwsec_init()`, `nvkm_gsp_fwsec_boot()`, `nvkm_gsp_fwsec_sb[_init]()` and `nvkm_gsp_fwsec_frts()`.
- Dependencies/integration: depends on VBIOS PMU tables, `nvfw` metadata, Falcon firmware/signing helpers, and GSP-managed WPR2/FRTS memory fields.
- Risks/study notes: pointer arithmetic into firmware and BIOS blobs is brittle; structure version handling is strict; register-based post-boot verification is generation-specific and sparse.
