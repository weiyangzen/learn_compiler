# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo74c1.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_bo74c1.c`
- Purpose: NV84 “CRYPT” copy-path helper used as a BO move engine.
- Important symbols/config: `nv84_bo_move_exec()` writes a compact register sequence (`NV74C1`, raw offsets `0x0304`..`0x0318`) using the prepared source/destination VMAs.
- Dependencies/integration: chosen by `nouveau_bo_move_init()` when class `0x74c1` is available; depends on `nouveau_mem(old_reg)->vma[]` and push helpers.
- Risks/study notes: minimal abstraction and raw method offsets make this ABI-sensitive; comments indicate this is used as a copy engine despite class naming.
