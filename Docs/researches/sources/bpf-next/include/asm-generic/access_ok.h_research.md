# Research: sources/bpf-next/include/asm-generic/access_ok.h

Source group: `group-003711-a84ba9915183`
Grouped report: `Docs/researches/groups/group-003711-a84ba9915183_research.md`

## `sources/bpf-next/include/asm-generic/access_ok.h`
- Purpose: generic implementation of user-pointer range validation.
- Important symbols: `TASK_SIZE_MAX`, `__access_ok()`, and `access_ok()`.
- Dependencies/integration: depends on architecture `TASK_SIZE`, MMU config, and alternate user address space config. Intended to be overridden by architectures with special needs.
- Risks/study notes: the core overflow-safe check is `addr <= limit - size`; this only works because `size <= limit` is checked first. The function intentionally short-circuits to true on no-MMU or separate-address-space configurations.
