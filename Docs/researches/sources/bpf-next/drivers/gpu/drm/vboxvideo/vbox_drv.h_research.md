# Research: sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.h

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.h`
- Purpose: central private-header for `vboxvideo` types, constants, helper prototypes, and small inline I/O helpers.
- Important symbols: driver version/name macros; VRAM/guest-heap layout macros like `GUEST_HEAP_OFFSET`, `HOST_FLAGS_OFFSET`; `struct vbox_private`, `struct vbox_connector`, `struct vbox_crtc`, `struct vbox_encoder`; `to_vbox_*` helpers; prototype declarations.
- Dependencies/configuration: includes DRM encoder/GEM VRAM headers plus protocol headers `vboxvideo_guest.h`, `vboxvideo_vbe.h`, `hgsmi_ch_setup.h`.
- Integration role: shared state contract across all VirtualBox DRM source files.
- Risks: layout macros directly drive mapping and host-flag addressing, so mismatches with host expectations would be severe.
- Study notes: `vbox_private` tracks both guest-heap/VBVA transport state and KMS-facing state like cached mode hints and cursor image data.
