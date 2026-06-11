# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/Makefile

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/Makefile`
- Purpose: Kbuild manifest for Xe KUnit objects.
- Important symbols/config: `CONFIG_DRM_XE_KUNIT_TEST` gates both live and normal test modules; `xe_live_test.o` vs `xe_test.o` object lists.
- Dependencies: Kbuild object aggregation, separate module entry files.
- Integration role: decides which test compilation units are linked into “live” hardware-facing versus regular/fake-device KUnit modules.
- Risks: file list here is authoritative for test coverage build-inclusion; omitted test sources will silently not run.
- Study notes: `xe_bo.c`, `xe_dma_buf.c`, `xe_migrate.c`, `xe_mocs.c`, and `xe_guc_g2g_test.c` are live-only.
