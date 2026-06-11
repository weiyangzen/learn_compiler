# Research: sources/bpf-next/arch/x86/math-emu/fpu_tags.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_tags.c`
- Purpose: Tag-word manipulation and simple register-classification helpers.
- Important symbols: `FPU_pop()`, `FPU_gettag*()`, `FPU_settag*()`, `FPU_Special()`, `isNaN()`, `FPU_empty_i()`, `FPU_stackoverflow()`, and `FPU_copy_to_reg*()`.
- Dependencies/integration: Shared utility layer used by nearly every instruction handler.
- Risks/study notes: Tag-word storage is compact 2-bit-per-register state, so most helpers are bitfield edits. `FPU_Special()` deliberately folds denorm/infinity/NaN classification from exponent/significand patterns.
