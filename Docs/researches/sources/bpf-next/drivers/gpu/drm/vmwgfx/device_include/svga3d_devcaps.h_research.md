# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_devcaps.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_devcaps.h`
Purpose: enumerates SVGA 3D capability indices and hardware-version helpers used to query virtual device feature support.

Important symbols/configuration: `SVGA3D_MAKE_HWVERSION`, `SVGA3D_MAJOR_HWVERSION`, `SVGA3D_MINOR_HWVERSION`; `SVGA3dHardwareVersion`; a long series of `SVGA3D_DEVCAP_*` indices up to `SVGA3D_DEVCAP_MAX`; DX-format capability flags such as `SVGA3D_DXFMT_SUPPORTED`; and `SVGA3dDevCapResult`, a union for bool/int/uint/float cap values.

Dependencies/integration: includes `svga3d_types.h` and provides the symbolic indices likely used with registers/FIFO cap tables defined elsewhere. It is part of device probing and feature gating.

Risks/study notes: these are numeric protocol constants, so renumbering is impossible. Several “DEAD” and “MISSING” markers indicate historical holes that must remain reserved. Capability interpretation is type-sensitive, hence the `SVGA3dDevCapResult` union.
