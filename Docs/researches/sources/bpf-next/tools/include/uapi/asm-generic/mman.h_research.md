# Research: sources/bpf-next/tools/include/uapi/asm-generic/mman.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/mman.h`
- Purpose: extends generic mman constants with a few additional mapping/locking flags.
- Important symbols: `MAP_GROWSDOWN`, `MAP_DENYWRITE`, `MAP_EXECUTABLE`, `MAP_LOCKED`, `MAP_NORESERVE`, `MCL_*`, `SHADOW_STACK_SET_*`.
- Dependencies: `<asm-generic/mman-common-tools.h>`.
- Integration role: arch-neutral UAPI include for memory-mapping flags used by tools.
- Risks/study notes: shadow-stack flags are exposed as constants only; actual syscall availability/support is outside this header.
