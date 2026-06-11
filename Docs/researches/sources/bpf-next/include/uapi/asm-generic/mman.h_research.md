# Research: sources/bpf-next/include/uapi/asm-generic/mman.h

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/asm-generic/mman.h`
- Purpose: extends `mman-common.h` with additional mapping/locking flags and shadow-stack setup flags.
- Important symbols/config: `MAP_GROWSDOWN`, `MAP_LOCKED`, `MAP_NORESERVE`, `MCL_*`, `SHADOW_STACK_SET_TOKEN`, `SHADOW_STACK_SET_MARKER`.
- Dependencies/integration: standard UAPI memory-mapping header for asm-generic users.
- Risks/study notes: comments preserve the hugetlb bit reservation contract.
