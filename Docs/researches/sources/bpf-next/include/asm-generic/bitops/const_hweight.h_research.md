# Research: sources/bpf-next/include/asm-generic/bitops/const_hweight.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/bitops/const_hweight.h`
- Purpose: compile-time and mixed-mode population-count helpers.
- Important symbols: `__const_hweight{8,16,32,64}`, runtime-selecting `hweight*`, constant-enforcing `HWEIGHT*`, and width-invariant `HWEIGHT`.
- Dependencies/integration: combines compiler constant detection with architecture/runtime hweight backends.
- Risks/study notes: macro-heavy and can be surprising in type promotion contexts; the `BUILD_BUG_ON_ZERO` pattern is used to force constant-only usage in `HWEIGHT*`.
