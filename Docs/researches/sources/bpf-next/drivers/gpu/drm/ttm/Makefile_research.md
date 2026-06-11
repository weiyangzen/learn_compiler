# Research: sources/bpf-next/drivers/gpu/drm/ttm/Makefile

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/ttm/Makefile`
- Purpose: Kbuild manifest for the DRM TTM core library objects and optional test subtree.
- Important symbols/config: `ttm-y` lists the core object files compiled into `ttm.o`; `ttm-$(CONFIG_AGP)` conditionally adds `ttm_agp_backend.o`. `obj-$(CONFIG_DRM_TTM)` exports the aggregate module/object, while `obj-$(CONFIG_DRM_TTM_KUNIT_TEST)` descends into `tests/`.
- Dependencies: Build-time only; ties TTM feature coverage to `CONFIG_DRM_TTM`, `CONFIG_AGP`, and KUnit test enablement.
- Integration role: Defines the compilation unit boundary for the TTM subsystem within DRM and the hook for its KUnit tests.
- Risks/study notes: This file is the authoritative object list for subset-A TTM core presence; any source-level research of TTM symbols should align with this object ordering and config gating.
