# Research: sources/bpf-next/drivers/gpu/drm/radeon/ni.h

Source group: `group-001780-1e637ddb1b6a`
Grouped report: `Docs/researches/groups/group-001780-1e637ddb1b6a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ni.h`
- Purpose: minimal private NI header exposing a few cross-translation-unit helpers from `ni.c`.
- Important symbols/configuration: `cayman_cp_int_cntl_setup()` writes per-ring CP interrupt control; `cayman_vm_decode_fault()` formats VM fault state; `cayman_gpu_check_soft_reset()` returns the aggregated reset mask.
- Dependencies: only forward-declares `struct radeon_device`; it relies on other headers for actual register and type definitions.
- Integration role: gives other NI source files access to reset/fault/interrupt helpers without pulling in the full implementation.
- Risks: the API surface is intentionally tiny, so most NI behavior remains implicit and hidden in `.c` files; that increases coupling through shared `rdev` layout rather than explicit interfaces.
- Study notes: this header is a marker for “core NI helpers”; DPM-private data lives separately in `ni_dpm.h`.
