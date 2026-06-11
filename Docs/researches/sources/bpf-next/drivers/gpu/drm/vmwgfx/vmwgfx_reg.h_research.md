# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_reg.h

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_reg.h`
- Purpose: tiny kernel-space SVGA register helper header.
- Important symbols: `struct svga_guest_mem_descriptor`, `struct svga_fifo_cmd_fence`, and sync flags `SVGA_SYNC_GENERIC` / `SVGA_SYNC_FIFOFULL`.
- Dependencies/integration: pulls in `device_include/svga3d_reg.h`, so it serves mainly as a thin vmwgfx-local augmentation layer over SVGA device definitions.
- Risks/study notes: ABI-facing layout matters because these structs mirror virtual hardware command/register formats.
