# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mob.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_mob.c`
- Purpose: guest-backed Memory Object (MOB) page-table construction/binding plus setup/teardown of SVGA object tables backed by MOBs.
- Important symbols: `struct vmw_mob` stores page-table BO, page count, page-table depth, root DMA page, and bound MOB id; `pre_dx_tables[]` / `dx_tables[]` define compile-time object-table layouts.
- Key logic: `vmw_mob_calculate_pt_pages()` sizes multi-level page tables; `vmw_mob_pt_setup()` builds level-0..2 page tables over scatter-gather DMA pages; `vmw_mob_bind()` emits `SVGA_3D_CMD_DEFINE_GB_MOB64`; `vmw_mob_unbind()` emits `DESTROY_GB_MOB`.
- Object-table integration: `vmw_otables_setup()` clones the right table template depending on `has_sm4_context(dev_priv)`, allocates one BO for all enabled tables, then issues `SET_OTABLE_BASE64` commands per table.
- Dependencies: uses TTM reservation/pinning, vmwgfx BO helpers, FIFO command reservation/commit, scatter-gather iteration (`vmw_piter`), and SVGA3D MOB/OTable command structures.
- Risks/study notes: several `BUG_ON`s encode hard assumptions around page-table depth and reservation success; failure unwinding is careful but partial setup means teardown correctness is important; 32-bit vs 64-bit builds change PPN entry width and MOB format constants.
