# Research: sources/bpf-next/include/uapi/drm/nova_drm.h

Source group: `group-003863-f7347afbcaeb`
Grouped report: `Docs/researches/groups/group-003863-f7347afbcaeb_research.md`

## `sources/bpf-next/include/uapi/drm/nova_drm.h`
- Purpose: minimal, explicitly unstable DRM test uAPI for the in-development Nova driver, used to exercise infrastructure rather than promise a stable contract.
- Important symbols/configuration: only three operations exist: `GETPARAM`, `GEM_CREATE`, and `GEM_INFO`; the sole documented param is `NOVA_GETPARAM_VRAM_BAR_SIZE`; BO structs only expose handle and size.
- Dependencies: includes `drm.h`; ioctl numbers are expressed through an `enum` instead of `#define`, explicitly to support Rust bindgen resolution.
- Integration role: provides a tiny surface for querying VRAM BAR size and creating/querying GEM objects while the driver and surrounding infrastructure are under development.
- Risks: the file says “Do not use, this is not a stable uAPI”; no extension or reserved-field scheme beyond simple pads is present; semantics can change without stable-ABI guarantees.
- Study notes: treat this as scaffolding. The notable design detail is the Rust-bindgen-friendly enum-based ioctl constants, which differs from the conventional macro style in neighboring DRM headers.
