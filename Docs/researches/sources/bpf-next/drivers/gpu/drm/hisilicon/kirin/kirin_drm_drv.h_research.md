# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.h

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.h`
- Purpose: common private structs and hardware-profile interface for the Kirin DRM stack.
- Important symbols/config: `struct kirin_drm_data` bundles supported formats, plane counts, DRM ops tables, and HW context alloc/cleanup hooks; container macros wrap embedded DRM objects.
- Dependencies: DRM and platform-device types from included context.
- Integration role: abstraction boundary between the generic Kirin master driver and the ADE-specific implementation.
- Risks/study notes: opaque `void *hw_ctx` keeps coupling low but pushes type safety into per-backend files.
