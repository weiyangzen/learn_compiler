# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_reg.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_reg.h`
Purpose: convenience umbrella header for SVGA 3D hardware definitions.

Important symbols/configuration: it only includes `svga_reg.h`, `svga3d_types.h`, `svga3d_limits.h`, `svga3d_cmd.h`, `svga3d_dx.h`, and `svga3d_devcaps.h`.

Dependencies/integration: intended as the single include point for code that needs the full SVGA 3D protocol surface.

Risks/study notes: include-order is curated here; cyclic/header-order issues in the protocol headers would surface through this file first.
