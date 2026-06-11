# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate_shaders.c

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_validate_shaders.c`
- Purpose: one-time validator for immutable VC4 shader BOs; enforces memory-safety constraints on QPU shaders because VC4 lacks an IOMMU, and builds relocation metadata for uniforms and texture samples.
- Important symbols: `vc4_shader_validation_state` tracks instruction pointer, branch targets, TMU setup state, live clamp/immediate facts, and uniform-address requirements; `vc4_validate_shader()` is the entry point returning `vc4_validated_shader_info`; `vc4_validate_branches()`, `check_instruction_writes()`, `check_instruction_reads()`, `validate_uniform_address_write()`, and `check_tmu_write()` implement the core policy.
- Key validation rules: only bounded TMU/direct reads are allowed; uniform-address writes must be unconditional ADDs with expected immediate offsets; branches must be relative, aligned, in-bounds, and not in delay slots; threaded shaders may not touch the upper half of registers; VPM DMA trigger writes are rejected.
- Dependencies/integration: relies heavily on `QPU_GET_FIELD` and VC4 QPU register enums from `vc4_qpu_defines.h`, allocates metadata arrays in `vc4_validated_shader_info`, and encodes texture/uniform relocation expectations consumed later by validation/submit code.
- Risks/study notes: this is a dataflow-lite validator, not full CFG analysis, so correctness depends on conservative resets at branch targets and thread switches; direct-TMU safety hinges on clamp tracking (`live_max_clamp_regs`/`live_min_clamp_offsets`), making that logic the highest-value area to study first.
