# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_overlay.c

Source group: `group-001828-5f073c9eec93`
Grouped report: `Docs/researches/groups/group-001828-5f073c9eec93_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_overlay.c`
- Purpose: manages video overlay streams/Xv-style ports using FIFO escape commands.
- Important symbols: `struct vmw_overlay` owns a mutex and a fixed array of one `vmw_stream`; `vmw_overlay_send_put()` emits `SVGA_ESCAPE_VMWARE_VIDEO_SET_REGS` plus flush; `vmw_overlay_send_stop()` disables a stream.
- Buffer handling: `vmw_overlay_move_buffer()` chooses VRAM-only vs VRAM-or-GMR pinning depending on active display-unit mode; pause/stop paths remove the no-evict pin and optionally keep the buffer around for later resume.
- Public integration: `vmw_overlay_ioctl()` validates stream ownership and BO handle, then updates or stops the stream; KMS code calls `vmw_overlay_pause_all()` / `resume_all()` around scanout BO changes.
- Dependencies: escape-command structs from `svga_overlay.h`/`svga_escape.h`, vmwgfx BO pin/unpin helpers, resource lookup, and active display-unit mode.
- Risks/study notes: only one stream is supported (`VMW_MAX_NUM_STREAMS 1`); stream state is shared mutable state under a single mutex, and stop/resume correctness depends on buffer reference ownership and `saved` register snapshots.
