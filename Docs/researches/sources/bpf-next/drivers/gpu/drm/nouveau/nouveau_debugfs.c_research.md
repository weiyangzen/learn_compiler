# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_debugfs.c

Source group: `group-001734-1feff5baef4f`
Grouped report: `Docs/researches/groups/group-001734-1feff5baef4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_debugfs.c`
- Purpose: debugfs support exposing VBIOS image, strap register, pstate control, and GPU virtual address info.
- Important symbols/config: `nouveau_debugfs_vbios_image`, `nouveau_debugfs_strap_peek`, `nouveau_debugfs_pstate_get/set`, `nouveau_debugfs_gpuva`, `nouveau_drm_debugfs_init`, `nouveau_debugfs_init/fini`, and global module-level root init/fini.
- Dependencies/integration: depends on runtime PM, NVIF control methods (`NVIF_CONTROL_PSTATE_*`), DRM debugfs helpers, UVMM region tracking, and `drm->vbios`.
- Risks/study notes: `vbios.rom` emits raw bytes through `seq_printf("%c")`; pstate writes are privileged debug controls and runtime-PM-sensitive. GPUVA dumping walks live client lists under locks.
