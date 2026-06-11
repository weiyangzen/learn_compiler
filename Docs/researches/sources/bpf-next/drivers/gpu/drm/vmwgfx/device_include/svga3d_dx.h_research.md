# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_dx.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga3d_dx.h`
Purpose: packed ABI header for DX10/DX11-era SVGA 3D commands, cotable entry formats, and DX context memory layouts.

Important symbols/configuration: defines many small DX enums/limits, then a large set of command structs such as `SVGA3dCmdDXSetShader`, `SVGA3dCmdDXDrawIndexedInstanced`, `SVGA3dCmdDXDefineShaderResourceView`, `SVGA3dCmdDXDefineBlendState`, `SVGA3dCmdDXDefineRasterizerState_v2`, `SVGA3dCmdDXSetUAViews`, and `SVGA3dCmdDXSetCOTable`. It also defines persistent MOB formats like `SVGADXContextMobFormat` and `SVGADXShaderIfaceMobFormat`.

Dependencies/integration: includes `svga_reg.h`, `svga3d_limits.h`, and `svga3d_types.h`. This extends the command/type system from `svga3d_cmd.h` into the DX pipeline and appears central for command-buffer submission and context serialization.

Risks/study notes: very high ABI sensitivity. Packed layout, array sizes, padding fields, and max constants must match host expectations exactly. Many structs intentionally contain trailing variable payloads or opaque padding for fixed-size cotable entries; those are easy places to introduce silent breakage. Follow-up study should map which driver files marshal these commands.
