# Research: sources/bpf-next/include/uapi/drm/radeon_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/radeon_drm.h`
- Purpose: large legacy + KMS Radeon DRM UAPI spanning classic command processor control, SAREA/shared-state protocols, buffer/texture submission, IRQ/fence-like synchronization, and newer GEM/CS/VM interfaces.
- Important symbols/configuration: early sections define legacy upload/state packet enums (`RADEON_UPLOAD_*`, `RADEON_EMIT_*`, `R200_EMIT_*`, `R300_CMD_*`) and SAREA structures such as `drm_radeon_sarea_t`; later sections define KMS-era ioctls like `DRM_IOCTL_RADEON_GEM_CREATE`, `...CS`, `...INFO`, `...GEM_VA`, `...GEM_USERPTR`.
- Core ABI surface: there are effectively two ABIs in one file. The old path uses typed command buffers, cliprects, and state packets; the newer path uses GEM handles, domains, tiling flags, BO mmap/pread/pwrite, chunked CS submission (`drm_radeon_cs_chunk`, `drm_radeon_cs_reloc`, `drm_radeon_cs`), VA mapping, and info queries.
- Dependencies/integration: depends on `drm.h` and shared DRM types like `drm_clip_rect`/`drm_tex_region`; integrates tightly with userspace drivers/X server through frozen numeric defines and mirrored headers, which comments explicitly warn must stay synchronized.
- Risks/study notes: this is ABI-dense and backward-compatibility constrained. Key risks are mixing legacy and GEM-era semantics, relying on deprecated SAREA state, misusing domain/tiling/VM flags, or assuming `userptr` reliability when the header explicitly warns against that. Study it in layers: legacy CP path, memory-management path, then modern GEM/CS/VM path.
