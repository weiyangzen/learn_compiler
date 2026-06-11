# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/tcm.h

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/tcm.h`
- Purpose: generic TILER container manager interface plus inline helpers for reservation, freeing, slicing, validation, and geometry calculations.
- Important symbols: `struct tcm`, `struct tcm_area`, inline wrappers `tcm_reserve_1d/2d`, `tcm_free`, `tcm_slice`, `tcm_area_is_valid`, size/width/height helpers, `tcm_1d_limit`, `tcm_for_each_slice`.
- Dependencies: kernel integer/bool/spinlock types and allocator-specific methods populated by implementations like SiTA.
- Integration role: abstraction layer separating TILER placement policy from users of reserved areas.
- Risks: wrappers perform only rudimentary validation and rely on implementations for deeper correctness; 1D and 2D coordinate semantics differ, making misuse easy.
- Study notes: `tcm_slice()` and `tcm_for_each_slice` are important for converting long 1D reservations into row-aligned chunks.
