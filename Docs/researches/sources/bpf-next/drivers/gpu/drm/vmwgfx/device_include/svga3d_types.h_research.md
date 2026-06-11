# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_types.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_types.h`
Purpose: foundational type and enum layer for the SVGA 3D protocol. It defines resource IDs, geometry structs, format enums, flag masks, render-state enums, shader/query types, OTables/COTables, and many other shared binary types.

Important symbols/configuration: notable high-value pieces are `SVGA3dSurfaceFormat`, `SVGA3dSurfaceAllFlags` and many `SVGA3D_SURFACE_*` masks, geometry structs like `SVGA3dRect/Box/SurfaceImageId`, pipeline enums such as `SVGA3dRenderStateName`, `SVGA3dPrimitiveType`, `SVGA3dShaderType`, query/result structs, and table-type enums `SVGAOTableType` and `SVGACOTableType`.

Dependencies/integration: includes `vm_basic_types.h` for fixed-width aliases and base macros. Nearly every other SVGA header in this subset builds on these definitions.

Risks/study notes: this file mixes pure wire types with policy/validation masks. Numerous disallowed-mask macros are effectively driver-side rules about surface usage combinations. Bitfield unions and 64-bit flag composition deserve care on cross-compiler/cross-arch builds. This is the best first file to study before `svga3d_cmd.h` and `svga3d_dx.h`.
