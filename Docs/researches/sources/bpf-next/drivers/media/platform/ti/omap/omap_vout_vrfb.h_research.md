# Research: sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.h

Source group: `group-002220-de733026503a`
Grouped report: `Docs/researches/groups/group-002220-de733026503a_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap/omap_vout_vrfb.h`
Purpose: compile-time interface for VRFB support routines used by the OMAP video-output driver.

Important symbols/configuration:
- Under `CONFIG_VIDEO_OMAP2_VOUT_VRFB`, exposes setup/release/buffer-prepare/offset functions.
- Otherwise provides no-op inline stubs so the main driver can compile without VRFB support.

Dependencies/integration:
- API surface is centered on `struct omap_vout_device`, `struct platform_device`, and `struct vb2_buffer`.
- Included by `omap_vout.c`; this is the compile-time seam between generic vout logic and optional VRFB implementation.

Risks:
- Behavior changes substantially when the config option is disabled: all VRFB hooks become inert, so rotation capability depends on callers also respecting `rotation_type`.

Study notes:
- Useful as the quickest map of which VRFB operations exist and when they are expected to run.
