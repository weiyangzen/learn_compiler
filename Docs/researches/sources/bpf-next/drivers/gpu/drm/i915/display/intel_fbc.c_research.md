# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fbc.c`
Purpose: full FBC implementation across gens, from capability checks and stolen-memory allocation to register programming, runtime invalidation, underrun recovery, and debugfs. Important symbols: `intel_fbc`, `intel_fbc_state`, per-gen `intel_fbc_funcs`, validation helpers for format/stride/rotation/size, dirty-rect support, sys-cache support, and atomic hooks like `intel_fbc_atomic_check()`, `intel_fbc_pre_update()`, `intel_fbc_update()`, `intel_fbc_flush()`. Dependencies/integration: wired into atomic plane/CRTC state, frontbuffer tracking, stolen memory manager, workarounds, display MMIO, and FIFO underrun handling; risks are heavy generation-specific branching, lock ordering (`fbc->lock` vs stolen lock), many WA-gated disable paths, and subtle plane/fence/stride constraints that can silently suppress FBC.
