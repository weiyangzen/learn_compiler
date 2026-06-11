# Research: sources/bpf-next/drivers/gpu/drm/xe/tests/xe_dma_buf.c

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/tests/xe_dma_buf.c`
- Purpose: live test matrix for dma-buf export/import behavior within the same driver under different attachment capabilities and residency constraints.
- Important symbols: `p2p_enabled()`, `is_dynamic()`, `check_residency()`, `xe_test_dmabuf_import_same_driver()`, `test_params[]`.
- Dependencies: dma-buf attachment ops, Xe BO residency helpers, PRIME import/export paths, PM runtime, live device enumeration.
- Integration role: checks that import shortcut/reuse, P2P limitations, dynamic invalidate support, and system/VRAM fallbacks behave as intended.
- Risks: behavior depends on config (`CONFIG_PCI_P2PDMA`), attachment ops, and whether devices are forced-different. Expected outcomes intentionally vary by parameter.
- Study notes: `test_params[]` is the real test spec; read that table first, then map the assertions in `check_residency()`.
