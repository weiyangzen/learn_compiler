# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/dc_fpu.c`
- Purpose: Centralized FPU protection nesting for DC code using floating-point operations in kernel context.
- Important symbols/config: Per-CPU `fpu_recursion_depth`; `dc_assert_fp_enabled()`, `dc_is_fp_enabled()`, `dc_fpu_begin()`, `dc_fpu_end()`; begin/end emit `TRACE_DCN_FPU`.
- Dependencies/integration: Wraps `kernel_fpu_begin/end()`, enforces `in_task()` and disables preemption across protected regions.
- Risks/study notes: Correct nesting is critical; negative depth is only warned after decrement, so mismatched begin/end can corrupt protection state; this file is the backing implementation for the macros in `dc_fpu.h`.
