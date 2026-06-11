# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_cmd.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_cmd.h`
Purpose: primary packed ABI header for VMware SVGA 3D FIFO commands. It enumerates command IDs and defines the exact binary layouts for pre-DX and guest-backed object commands sent to the virtual device.

Important symbols/configuration: `SVGAFifo3dCmdId` spans legacy, GB object, screen target, logic ops, and DX-related command IDs. `SVGA3dCmdHeader` gives the generic command envelope. The rest of the file is a large catalog of `#pragma pack(push, 1)` structs like `SVGA3dCmdDefineSurface`, `SVGA3dCmdSurfaceDMA`, `SVGA3dCmdDrawPrimitives`, `SVGA3dCmdDefineGBSurface_v4`, `SVGA3dCmdScreenCopy`, and table-entry structs such as `SVGAOTableSurfaceEntry`.

Dependencies/integration: includes `svga3d_types.h`, `svga3d_limits.h`, and `svga_reg.h`; consumers can build FIFO packets directly from these layouts. This header is effectively a device protocol spec shared by guest driver code and virtual hardware expectations.

Risks/study notes: ABI stability is the main concern. The packed structs, fixed-width aliases, and explicit field ordering must not drift. Bitfields like `SVGA3dSurfaceDMAFlags` and command IDs marked `DEAD`/`RESERVED` signal long-lived compatibility baggage. Study alongside `svga3d_types.h` and `svga3d_dx.h` to understand how old and DX-era command spaces coexist.
