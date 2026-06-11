# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.h

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.h`
- Purpose: public interface for OMAP GEM object management across the driver.
- Important symbols: constructors (`omap_gem_new`, `omap_gem_new_dmabuf`, `omap_gem_new_handle`), dumb buffer hooks, mmap helpers, PRIME hooks, pin/unpin, page access, SG access, DMA sync, tiled stride/rotated address helpers.
- Dependencies: forward-declares DRM, DMA-BUF, VM, SG, and page types; consumers need OMAP-specific flag definitions from other headers.
- Integration role: used by framebuffer, PRIME, fbdev, and scanout/plane code to pin buffers, access DMA addresses, or expose mmap offsets.
- Risks: interface exposes low-level lifetime-sensitive helpers (`get_pages`, `get_sg`, `pin`) without encoding ownership in types; callers must follow pairing rules documented in implementation.
- Study notes: header reveals the driver’s abstraction boundary well; compare with `omap_gem.c` to see which routines are safe in atomic vs sleeping context.
