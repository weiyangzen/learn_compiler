# Research: sources/bpf-next/include/drm/drm_client.h

Source group: `group-003716-667ffd2f65d2`
Grouped report: `Docs/researches/groups/group-003716-667ffd2f65d2_research.md`

## `sources/bpf-next/include/drm/drm_client.h`
- Purpose: internal DRM client framework for in-kernel clients such as fbdev emulation or simple display managers.
- Important symbols: `drm_client_funcs` lifecycle/event hooks (`free`, `unregister`, `restore`, `hotplug`, `suspend`, `resume`); `drm_client_dev` stores device/file handle, per-client modesets, suspension/hotplug flags; `drm_client_buffer` wraps a client-owned GEM/fb/mapping tuple; APIs cover init/register/release, buffer creation/mapping/flush, modeset creation/probe/check/commit/DPMS/vblank wait; iterator macros for client modesets and usable connectors.
- Dependencies: Linux mutex/lockdep/types/iosys-map, plus DRM connector/CRTC types and framebuffer/GEM/file structures.
- Integration role: provides a standard way for kernel consumers of KMS to open a DRM file, discover connectors/CRTCs, allocate dumb buffers, and drive modesets without going through userspace.
- Risks: concurrency is explicit. `restore` may race with `drm_open()` unless the client handles master acquisition itself. `modeset_mutex` must protect `modesets`, and `drm_client_for_each_modeset()` asserts that lock. The `gem` field in `drm_client_buffer` is marked discouraged for new code because framebuffer refs already own GEM lifetimes.
- Study notes: this header exposes a fairly complete internal “mini userspace” API. The `drm_client_for_each_connector_iter` macro intentionally filters out writeback connectors, which is an important policy detail.
