# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.c

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_voutlib.c`
Purpose: utility library for crop/window negotiation, default format/window initialization, simple page-based buffer allocation, and DSS-version helpers.

Important symbols/configuration:
- Geometry helpers: `omap_vout_default_crop()`, `omap_vout_try_window()`, `omap_vout_new_window()`, `omap_vout_new_crop()`, `omap_vout_new_format()`.
- Buffer helpers: `omap_vout_alloc_buffer()` / `omap_vout_free_buffer()` allocate raw page-backed buffers and mark pages reserved.
- Platform helpers: `omap_vout_dss_omap24xx()` and `omap_vout_dss_omap34xx()` gate scaling rules and VRFB behavior.

Dependencies/integration:
- Exported GPL symbols used by the main vout driver and VRFB helper.
- Scaling/crop logic depends on DSS revision-specific constraints, especially 24xx/34xx resize limits and the 768-pixel OMAP2420 vertical-resize restriction.

Risks:
- The allocator uses low-level page allocation and `SetPageReserved`; it is specialized and not interchangeable with normal DMA APIs.
- Window/crop adjustment silently clamps requests; user-visible behavior depends on these policy choices.

Study notes:
- This file contains most of the non-hardware policy for “what geometry requests are allowed”.
