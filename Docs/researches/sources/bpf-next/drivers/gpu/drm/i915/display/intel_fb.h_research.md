# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.h

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fb.h`
Declares the public framebuffer helper API: modifier capability queries, CCS plane mapping, tile geometry, offset helpers, GTT view computation, framebuffer creation, and DPT checks. This header is effectively the contract between framebuffer policy and plane programming/pinning code, so it is a good map for the major abstractions introduced in `intel_fb.c`.
