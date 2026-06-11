# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_escape.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_escape.h`
Purpose: vendor-specific SVGA escape command definitions outside the standard FIFO command set.

Important symbols/configuration: namespace IDs `SVGA_ESCAPE_NSID_VMWARE` and `SVGA_ESCAPE_NSID_DEVEL`; fullscreen hint constants; packed `SVGAEscapeHintFullscreen` payload.

Dependencies/integration: likely used with the generic `SVGA_CMD_ESCAPE`/`SVGAFifoCmdEscape` path defined in `svga_reg.h`.

Risks/study notes: escape commands are loosely typed extension points, so namespace and payload-size correctness matter. The file is small but ABI-facing.
