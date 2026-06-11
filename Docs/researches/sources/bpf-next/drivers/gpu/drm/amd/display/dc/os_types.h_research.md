# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/os_types.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/os_types.h`
- Purpose: AMD display-core OS abstraction header for Linux types, debug/assert macros, and endian tagging.
- Important symbols: `BIGENDIAN_CPU`/`LITTLEENDIAN_CPU`, `dm_output_to_console`, `dm_error`, `ASSERT_CRITICAL`, `ASSERT`, `BREAK_TO_DEBUGGER`, `DC_ERR`.
- Dependencies: Linux kernel headers, DRM headers, `cgs_common.h`, and optionally `amdgpu_dm/dc_fpu.h` under `CONFIG_DRM_AMD_DC_FP`.
- Integration role: foundational header used across the display core; visible files rely on `ASSERT` and `BREAK_TO_DEBUGGER` from here.
- Risks/study notes: assertions are not side-effect free because they may trigger `kgdb_breakpoint()` under debug configs; `DC_ERR` both logs and breaks, so it is a strong failure path, not a passive error reporter.
