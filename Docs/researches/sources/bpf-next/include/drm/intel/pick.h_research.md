# Research: sources/bpf-next/include/drm/intel/pick.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/pick.h`
Utility macros for picking register offsets: `_PICK_EVEN` computes evenly spaced sequences, `_PICK_EVEN_2RANGES` handles two spaced ranges with a constexpr split point, and `_PICK` indexes a literal array for irregular cases. It depends on compile-time helpers such as `BUILD_BUG_ON_ZERO` and `__is_constexpr`, and integrates into MMIO address macro construction; study note is that `_PICK_EVEN` is preferred for constant-foldability/readability, while `_PICK` is more general but less structured.
