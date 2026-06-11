# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbdev.h`
Small fbdev emulation API surface with `CONFIG_DRM_FBDEV_EMULATION` gating. Important symbols: `INTEL_FBDEV_DRIVER_OPS`, setup/probe accessors, and no-op inline stubs when fbdev is disabled. Integration role: keeps callers buildable regardless of config; study note is that all real behavior lives in `intel_fbdev.c`/`intel_fbdev_fb.c`.
