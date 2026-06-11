# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_overlay.h

Source group: `group-001824-4bd9a138e331`
Grouped report: `Docs/researches/groups/group-001824-4bd9a138e331_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/device_include/svga_overlay.h`
Purpose: definitions for VMware video overlay escape commands and overlay register programming.

Important symbols/configuration: overlay pixel formats (`SVGA_OVERLAY_FORMAT_*`), escape command constants for video register set/flush, and FIFO/escape payload structs like `SVGAEscapeVideoSetRegs`, `SVGAFifoEscapeCmdVideoSetAllRegs`.

Dependencies/integration: includes `svga_reg.h` for `SVGA_VIDEO_NUM_REGS` and shared base types. This header supports video-overlay control paths distinct from the main 3D command stream.

Risks/study notes: structs with trailing `items[1]` are variable-length payload templates, so allocation/marshalling code must size them carefully. Overlay format support is limited and old-style.
