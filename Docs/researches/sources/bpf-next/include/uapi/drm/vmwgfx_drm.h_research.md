# Research: sources/bpf-next/include/uapi/drm/vmwgfx_drm.h

Source group: `group-003864-246286aad3f5`
Grouped report: `Docs/researches/groups/group-003864-246286aad3f5_research.md`

## `sources/bpf-next/include/uapi/drm/vmwgfx_drm.h`
- Purpose: VMware SVGA/vmwgfx UAPI spanning device queries, host contexts/surfaces/shaders, execbuf/fence handling, BO allocation, overlays/streams, CPU sync, present/readback, layout update, guest-backed surfaces, messaging, and guest stats.
- Important symbols/configuration: ioctl namespace is broad, with older aliases intentionally overlaid (`ALLOC_DMABUF`/`ALLOC_BO`, `UNREF_DMABUF`/`HANDLE_CLOSE`); numerous small enums define handle types, shader/context/surface versions, fence flags, CPU-sync ops, and surface flags.
- Core ABI surface: `drm_vmw_execbuf_arg` plus `drm_vmw_fence_rep` form the central submission/synchronization path; surfaces are represented through create/ref unions for both legacy and guest-backed variants; BO allocation returns host-usable identifiers (`cur_gmr_id`, `cur_gmr_offset`) and mmap handles; many ioctls use unions to preserve ABI compatibility between request/response forms.
- Dependencies/integration: depends on `drm.h` and `drm_event`; integrates with the SVGA host command stream model, guest memory regions/MOBs, explicit fences/events, display presentation, and optional overlay/stream and shader subsystems.
- Risks/study notes: this is a large compatibility-heavy ABI with many deprecated-but-retained entry points and host-visible object IDs. Unions, aliased ioctls, and fence error semantics deserve careful study. A practical reading order is: getparam/BO allocation, execbuf/fences, surfaces/context lifecycle, then specialized features like streams, present, synccpu, and stats.
