# Research: sources/bpf-next/include/uapi/drm/qxl_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/qxl_drm.h`
- Purpose: QXL virtual GPU userspace ABI for GEM allocation/mapping, execbuffer submission, surface allocation, dirty-area updates, parameter queries, and client capability reporting.
- Important symbols/configuration: domain constants `QXL_GEM_DOMAIN_*`; reloc model via `struct drm_qxl_reloc` with `QXL_RELOC_TYPE_BO`/`QXL_RELOC_TYPE_SURF`; command submission uses `drm_qxl_command` arrays inside `drm_qxl_execbuffer`.
- Core ABI surface: minimal structs with direct handles and `__u64` user pointers; `DRM_IOCTL_QXL_EXECBUFFER` submits typed command buffers plus relocation arrays; `DRM_IOCTL_QXL_UPDATE_AREA` looks like the 2D damage/flush hook; `DRM_IOCTL_QXL_ALLOC_SURF` exposes explicit surface allocation separate from generic BOs.
- Dependencies/integration: includes `drm.h` only; integrates with GEM handles, mmap offsets, and command relocation patching into command buffers or destination BOs.
- Risks/study notes: this is a compact but pointer-heavy legacy ABI, so 32/64-bit compatibility and alignment rules in comments matter. The main study path is the alloc/map/execbuffer trio and how relocations link submitted command memory to BO/surface objects.
