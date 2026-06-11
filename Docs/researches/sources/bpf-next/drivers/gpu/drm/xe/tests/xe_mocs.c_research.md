# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_mocs.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_mocs.c`
- Purpose: live tests verifying programmed MOCS/L3CC tables and persistence across GT reset.
- Important symbols: `live_mocs_init()`, `read_mocs_table()`, `read_l3cc_table()`, `xe_live_mocs_kernel_kunit`, `xe_live_mocs_reset_kunit`.
- Dependencies: real GT MMIO/MCR access, forcewake, MOCS table generation (`get_mocs_settings`), GT reset.
- Integration role: confirms that runtime-programmed cacheability policy registers match software tables before and after reset.
- Risks: direct MMIO readback requires correct forcewake domain handling; test is skipped for SR-IOV VF.
- Study notes: `live_mocs_init()` logs the table metadata that the later readback functions validate.
