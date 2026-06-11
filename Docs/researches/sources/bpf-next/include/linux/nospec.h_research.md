# Research: sources/bpf-next/include/linux/nospec.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nospec.h`
- Purpose: generic speculation-mitigation helpers for bounds-checked indexing and per-task spec-control hooks.
- Key symbols: `barrier_nospec`, `array_index_mask_nospec()`, `array_index_nospec()`, `arch_prctl_spec_ctrl_get/set()`, `arch_seccomp_spec_mitigate()`.
- Dependencies/integration: depends on arch barriers and is used in code paths hardening array indexing against speculative out-of-bounds access.
- Risks/study notes: helpers rely on compiler barriers and bit tricks, not runtime branches; callers must still perform the architectural bounds check before `array_index_nospec()`.
