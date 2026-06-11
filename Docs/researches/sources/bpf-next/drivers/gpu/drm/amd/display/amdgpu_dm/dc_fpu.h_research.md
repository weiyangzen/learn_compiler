# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.h

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.h`
- Purpose: Public macros and declarations for FPU-protected DC sections.
- Important symbols/config: `DC_FP_START()`, `DC_FP_END()`, and `DC_RUN_WITH_PREEMPTION_ENABLED(code)`; macros are disabled with `BUILD_BUG()` when `_LINUX_FPU_COMPILATION_UNIT` is set.
- Dependencies/integration: Lets most DC code use traced, nest-aware FPU guards without calling low-level helpers directly; `CONFIG_DRM_AMD_DC_FP` controls whether preemption-temporary-unlock logic is active.
- Risks/study notes: Macro-based API is easy to use incorrectly around early returns; the compilation-unit guard prevents recursion into the implementation file itself.
