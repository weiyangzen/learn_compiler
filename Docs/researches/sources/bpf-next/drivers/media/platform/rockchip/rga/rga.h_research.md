# Research: sources/bpf-next/drivers/media/platform/rockchip/rga/rga.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rga/rga.h`
Core shared types for RGA: `rga_fmt`, `rga_frame`, per-context control/crop state, device state, per-buffer descriptor state, and MMIO helper inlines. Integration is straightforward across all RGA C files; the best study anchors are `rga_frame`’s cached `stride/size/crop`, `rga_vb_buffer`’s MMU descriptor ownership, and the separation between context controls and device-global execution state (`curr`, `ctrl_lock`, `mutex`).
